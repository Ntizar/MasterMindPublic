# Arquitectura

> Documento de diseño, no de aspiranzas. Todo lo que dice aquí existe y se puede comprobar con el
> comando que se cita. Última revisión: 26 de noviembre de 2026.

## 1. Vista general

Tres piezas con responsabilidades separadas. Si una asume trabajo de otra, el sistema se degrada.

```mermaid
flowchart TB
    subgraph M["MANDO — app del usuario"]
        M1[Chat / voz / tarjetas]
        M2[Aprobaciones y llamadas]
    end
    subgraph K["MOTOR — VM Linux 24/7"]
        K1[Gateway HTTP<br/>auth del dashboard]
        K2[Perfil A<br/>SOUL · memoria · sesiones]
        K3[Perfil B … G]
        K4[Tools + subagentes]
        K5[Cron]
    end
    subgraph C["CRITERIO — repo y disco"]
        C1[Skills de guardia<br/>53]
        C2[Park + índice<br/>763 / 828]
        C3[Notas, digests, receipts]
        C4[Reglas duras]
    end
    M1 --> K1 --> K2
    M2 --> K1
    K1 --> K3
    K2 --> K4
    K5 --> K2
    K2 --> C1
    K2 --> C2
    K4 --> C3
    K2 --> C4
```

- **El mando no ejecuta.** La app habla con el gateway, nunca con tu ordenador. No guarda claves ni
  credenciales del motor; el cifrado es de extremo a extremo y el relay solo ve sobres cerrados.
- **El motor no decide el criterio.** Ejecuta con las reglas que lee: SOUL, skills y memoria.
- **El criterio no corre.** Es texto versionado; si el motor no lo carga, no pasa nada.

## 2. Perfiles: aislamiento barato

Un perfil es un agente completo con su propio `SOUL.md`, memoria, skills, sesiones y gateway.

```
~/.hermes/                    perfil principal
  SOUL.md  config.yaml  memories/  skills/  state.db
~/.hermes/profiles/<nombre>/  un perfil especialista, misma estructura
```

Rutas del gateway: el principal en `/v1`, cada perfil en `/p/<nombre>/v1`. Todos comparten la misma
máquina y el mismo disco, así que **lo que aísla no es el proceso, es el contexto**: cada perfil
arranca con su SOUL y su memoria, y no ve el historial de los demás.

Medido en la máquina de producción: 7 perfiles (el principal y seis especialistas por dominio).

**Cuándo crear un perfil y cuándo un subagente:**

| Necesidad | Herramienta | Por qué |
|---|---|---|
| Trabajo pesado y efímero, contexto desechable | subagente (`delegate_task`) | Nace, trabaja y muere; su basura no entra en tu hilo |
| Un dominio con voz propia, memoria y crons | perfil | Persiste entre sesiones y tiene su propio SOUL |
| Colaboración entre varios agentes con el usuario delante | sala de grupo | Cada miembro responde con su perfil y su memoria |

## 3. El turno: qué pasa desde que escribes hasta que hay prueba

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario
    participant G as Gateway
    participant P as Perfil
    participant I as Índice de skills
    participant T as Tools
    U->>G: petición (texto, voz, botón)
    G->>P: abre o recupera sesión
    P->>P: SOUL + memoria + guardia
    P->>I: consulta por significado
    I-->>P: SKILL.md del dominio
    P->>T: ejecuta (script > varias llamadas)
    T-->>P: salida real
    P->>T: verifica en lo servido
    P-->>U: respuesta + receipt
```

Reglas de coste que no son estética:

1. **Tres pasos mecánicos son un script.** Los datos intermedios mueren en el intérprete; al chat
   vuelve el agregado.
2. **Más de ~8 llamadas o dos frentes independientes ⇒ delegar antes de empezar.** Un subagente
   tiene contexto desechable; el hilo principal, no.
3. **Las skills se cargan por significado, no por nombre.** El catálogo de guardia viaja siempre
   (~600 tok); el resto se busca y se carga solo cuando hace falta.

## 4. El catálogo de skills: cuatro estados

El error clásico es meter cientos de skills en el prompt «por si acaso»: 828 skills son ~14.200
tokens en **cada** petición. La solución no es borrar conocimiento, es estratificarlo.

| Estado | Dónde | Cuántas | Carga |
|---|---|---|---|
| **Guardia** | `~/.hermes/skills/` | 53 | Siempre, en el prompt |
| **Park** | `~/skills-park/` | 763 | Solo si la búsqueda la trae |
| **Índice** | ChromaDB (`mastermind-skills`) | 828 vectores | Puerta de entrada al park |
| **Archivo** | `agent/skills/.archive/` | 88 | Nunca; el índice las ignora |

Flujo de una skill:

```
nace en el repo ──► se indexa (descripción, ~1/3 del coste del documento entero)
      │                     │
      │                     └──► se busca por significado: top 5 por coseno (+ rerank opcional)
      ▼
se usa dos veces ──► rescatar-skill.py ──► guardia
no se usa en 6 semanas y ningún cron la declara ──► .archive/ con su motivo
```

Dos trampas que ya han costado un fallo silencioso:

- Un cron con `skills: [x]` **no busca en el park**. Si `x` está aparcada, el job arranca sin sus
  reglas y no avisa. Lo vigila `scripts/doctor.py`, check `cron:skills`.
- El intérprete de un cron va **absoluto**. Un `python3` pelado es un fallo garantizado el día que
  cambie el `PATH`.

## 5. Memoria: tres capas y un presupuesto

| Capa | Formato | Regla |
|---|---|---|
| Hechos globales | `MEMORY.md`, `USER.md` | Aplica a cualquier sesión. Presupuesto duro de caracteres: al llenarse se consolida, no se deja de guardar |
| Procedimientos | `SKILL.md` | Solo importa al hacer esa tarea. Se carga bajo demanda |
| Historia | `notes/`, digests | Solo importa para entender qué pasó. No se carga: se busca |

Regla de asignación: **si te lo preguntarías en cualquier sesión, es memoria; si solo importa al
hacer esa tarea, es skill; si solo importa para entender qué pasó, es nota.** Lo que se repite en dos
sitios se borra de uno.

## 6. Crons: lo único que trabaja cuando nadie mira

Medido: 26 programados, 21 activos. Dos modos, y la diferencia importa:

- **`no-agent`**: ejecuta un script y entrega su salida. Coste cero de modelo. Es el modo por defecto
  para mantenimiento, recolección y publicación.
- **agente**: abre un turno completo con SOUL, skills y tools. Se reserva para lo que necesita
  criterio (digest, revisión semanal, decisiones editoriales).

Controles mínimos que ya están implementados:

- **Vigía**: un cron que falla no avisa solo; hay un job que lo detecta y lo cuenta.
- **Doctor**: `last_status` miente hasta la siguiente ejecución. Arreglar un cron no borra su último
  fallo: hay que esperar o lanzarlo a mano.
- **Silencio**: una respuesta que empieza por `[SILENT]` no notifica. Es lo que evita 21 avisos
  nocturnos.
- **Entrega**: los informes se escriben en el chat del bot como nota, sin gastar un turno de modelo.

## 7. Verificación: la parte que no se puede saltar

Toda afirmación de «hecho» necesita una prueba que otro pueda repetir:

| Trabajo | Prueba admitida |
|---|---|
| Web | URL viva + DOM real (no el HTML del repo) |
| Código | Test ejecutado o `lint` limpio |
| Datos | Consulta con su salida |
| Fichero generado | SHA256 + tamaño |
| Cron | `last_status: ok` de la **siguiente** ejecución |

Y dos puertas duras: **sin prueba no se dice «listo»** (se dice «comprobando» y se busca la prueba) y
**nunca se inventa una salida**. Si una tool falla y bloquea el camino, se dice y se propone la
alternativa.

## 8. Límites de la máquina (y por qué condicionan el diseño)

Producción corre en una VM modesta: 2 vCPU, 3,9 GB de RAM, sin swap, sin `sudo`.

Consecuencias reales, no teóricas:

- **No se encienden todas las capas de un proyecto de golpe**: el OOM killer se lleva por delante el
  gateway. Se levanta por fases y se comprueba memoria entre fases.
- **El navegador headless se lanza con el driver ya instalado**, nunca con `playwright install`.
- **El entrenamiento no vive aquí**: si hace falta GPU, se hace en la máquina local y se sube el
  artefacto.
- **El disco se poda todas las noches** (backups, runs, capturas) o el sistema se para solo.

## 9. Por qué git y por qué markdown

- **Git es la fuente de verdad** de lo que el agente sabe: si no está commiteado, no existe; y si está
  en el repo, no necesariamente es lo que se está sirviendo (por eso se verifica en lo servido).
- **Markdown plano** evita lock-in y permite revisar un cambio con `git diff`.
- **El repo no se borra**: se crea o se modifica. Lo retirado va a `legacy/` con su motivo, porque un
  repo que borra su historia no se puede auditar.

## 10. Multi-modelo desde el diseño

El modelo vive en **un único sitio** (`config.yaml` del perfil), nunca en un script ni en este
documento. Los scripts leen endpoint y clave de variables de entorno. Cambiar de proveedor es cambiar
una línea; si un turno sale caro, se ajusta la palanca medida en el protocolo de velocidad (tamaño de
contexto, skills cargadas, effort de razonamiento) antes que cambiar de modelo a ciegas.
