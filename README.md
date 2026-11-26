# MasterMind

**Cómo se monta un agente que trabaja cuando tú no estás.** No es un framework: es una forma de
organizar un motor (Hermes), un mando a distancia (Conduit) y un criterio propio (skills, crons y
reglas) para que el sistema siga produciendo a las 4 de la mañana sin que nadie le explique nada.

> 🔗 **Landing:** https://ntizar.github.io/MasterMindPublic/
> 📖 **Cómo montarlo:** [docs/GUIA-COMPLETA.md](docs/GUIA-COMPLETA.md)
> 🧱 **Arquitectura al detalle:** [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md)

> Hecho con ❤️ por David Antizar

---

## Lo primero: qué es y qué no es

**No es** un orquestador de agentes inventado aquí. En 2026 el motor ya trae eso: subagentes,
perfiles, cron, sesiones, herramientas. Reimplementarlo solo añade una capa que se rompe.

**Sí es** el trabajo que el motor no hace por ti:

| Capa | Quién | Qué aporta |
|---|---|---|
| **Mando** | Conduit (app de iPhone/Watch + plugin) | Escribir, dictar, llamar, aprobar y ver tarjetas. No ejecuta nada. |
| **Motor** | Hermes en una VM Linux 24/7 | Perfiles, sesiones, tools, subagentes, cron, gateway. |
| **Criterio** | Este repo | Qué sabe hacer el sistema (skills), qué hace solo (crons), qué no se permite (reglas) y dónde queda la prueba (receipts). |

La frase que resume el rediseño: **el motor pone las manos, el móvil pone el mando, y lo que queda
aquí es el criterio.**

## Estado medido

No hay cifras de folleto: esto es lo que devuelven los comandos, a 26 de noviembre de 2026.

| Dato | Valor | Cómo se comprueba |
|---|---|---|
| Skills en el catálogo | **828** indexadas | `agent/skills/index.json` (`total_skills`) |
| Vectores en ChromaDB | **828** | `chroma.sqlite3` → `select count(*) from embeddings` |
| Skills aparcadas | **763** | `find ~/skills-park -name SKILL.md \| wc -l` |
| Skills de guardia (instaladas) | **53** | `find ~/.hermes/skills -name SKILL.md \| wc -l` |
| Skills archivadas | **88** | `find agent/skills/.archive -name SKILL.md \| wc -l` |
| Crons programados / activos | **26 / 21** | `hermes cron list` |
| Perfiles del motor | **7** (principal + 6 especialistas) | `hermes profile list` |
| Coste del catálogo en cada petición | **~600 tok** (guardia) vs **~14.200 tok** (catálogo entero) | volcado de request medido |

Ese último número es la razón de que exista el *park*: 828 skills viven en disco, pero solo 53
viajan en el prompt de cada petición.

## Las tres capas

```mermaid
flowchart LR
    subgraph MANDO["Mando · iPhone"]
        A[Escribo o dicto]
        B[Tarjeta / aprobación]
    end
    subgraph MOTOR["Motor · VM Linux 24/7"]
        C[Gateway<br/>/p/&lt;perfil&gt;/v1]
        D[Perfil<br/>SOUL + memoria + skills]
        E[Tools: terminal,<br/>ficheros, navegador, APIs]
        F[Crons<br/>21 activos]
    end
    subgraph CRITERIO["Criterio · este repo"]
        G[Skills con sus trampas]
        H[Reglas duras]
        I[Notas y digests]
    end
    A -->|cifrado E2E| C
    C --> D
    D -->|busca por significado| G
    D --> E
    E -->|verifica en lo servido| B
    F --> D
    D --> H
    D --> I
```

- **Mando.** La app habla con el gateway del perfil, no con tu ordenador. Todo va cifrado de extremo
  a extremo por un relay; el móvil nunca tiene claves ni credenciales.
- **Motor.** Un proceso por perfil, con su propio SOUL, su memoria, sus skills y sus sesiones.
  El trabajo pesado vive aquí: terminal, navegador, ficheros, llamadas a APIs.
- **Criterio.** Lo que hace que el motor no improvise: procedimientos escritos, reglas que prohíben
  decir «listo» sin prueba, y el registro de qué pasó cada noche.

## El flujo de una petición

1. **Entrada.** Escribes, dictas o tocas un botón de una tarjeta. El plugin cifra y lo manda al
   gateway del perfil que toca.
2. **Arranque del turno.** El perfil carga su SOUL, su memoria y el catálogo de guardia.
3. **Selección de conocimiento.** Si la tarea huele a un dominio que no está en guardia, se busca por
   significado en los 828 y se carga ese `SKILL.md`.
4. **Clasificación.** ¿Lo hago aquí, lo delego a un subagente desechable, o lo mando a un workstream
   de fondo? Más de ~8 llamadas o dos frentes independientes ⇒ delegar antes de empezar.
5. **Ejecución.** Tres pasos mecánicos son un script, no tres llamadas. Los datos intermedios mueren
   en el intérprete y al chat solo vuelve el agregado.
6. **Verificación.** Se comprueba en lo que se sirve (URL viva, DOM real, test, SHA), nunca en lo que
   está guardado en el repo.
7. **Entrega.** Respuesta y, si hay algo que mirar, una tarjeta. Si no estás delante: push, y si
   corre prisa, llamada.
8. **Rastro.** Receipt verificable en la nota del día y, si el procedimiento se va a repetir, una
   skill nueva. El cron sigue trabajando cuando cierras el chat.

```mermaid
sequenceDiagram
    participant T as Tú (iPhone)
    participant P as Plugin Conduit
    participant G as Gateway (perfil)
    participant S as Skills (ChromaDB)
    participant X as Tools / subagentes
    T->>P: mensaje o botón
    P->>G: turno cifrado
    G->>S: consulta por significado
    S-->>G: SKILL.md del dominio
    G->>X: ejecuta y verifica
    X-->>G: prueba (URL, test, SHA)
    G-->>P: respuesta + tarjeta
    P-->>T: push o llamada
```

## Dónde vive el conocimiento

Tres capas, tres reglas. Elegir mal la capa es la forma más común de fabricar deuda:

- **Skill** — procedimiento: cómo se hace algo, con sus trampas. Si un dominio se trabajó dos veces,
  la segunda se escribe como skill.
- **Memoria** — hecho que aplica a cualquier sesión: identidad, entorno, convenciones sin dueño.
  Declarativo, compacto, con presupuesto de caracteres.
- **Nota o digest** — historia: qué pasó, cuándo, con qué evidencia. No se carga en el turno.

Y un cuarto estado, el que evita el problema del catálogo infinito:

- **Guardia** (`~/.hermes/skills/`) — 53 skills que sí viajan en cada petición. Objetivo: 15–25.
- **Park** (`~/skills-park/`) — 763 skills con la taxonomía intacta, encontrables por significado.
- **Archivo** (`agent/skills/.archive/`) — 88 muertas con su motivo escrito. El índice las ignora.

Rescatar una del park cuando se usa dos veces:

```bash
cp -r ~/skills-park/<nombre> ~/.hermes/skills/<categoria>/   # park → guardia
~/.mastermind/venv/bin/python scripts/indexar-skills.py       # reindexar siempre
```

Parkar lo que sobra (lo que no sea núcleo):

```bash
mv ~/.hermes/skills/<categoria>/<nombre> ~/skills-park/<nombre>
```

Y si un skill no se usa en seis semanas y ningún cron lo declara: `.archive/` con una línea de motivo.

## Lo que trabaja de noche

21 crons activos. No son decoración: cada uno tiene un destinatario y una prueba.

| Familia | Ejemplos reales |
|---|---|
| Mantenimiento | backup diario, poda del disco, poda de runs, métricas del flujo |
| Contenido | analítica, buscador, ofertas, noticias, i18n, publicador |
| Producto | cosecha de catálogo, salud, blog, ronda nocturna |
| Sistema | digest diario, revisión semanal, ejecutor de la bandeja de entrada (cada 5 min) |

La regla que aprendimos a golpes: **el intérprete de un cron va absoluto** y el job no busca skills
en el park. Si un cron declara una skill aparcada, arranca sin sus reglas y no avisa. Lo detecta
`scripts/doctor.py`, check `cron:skills`.

## Cinco cosas que ya han costado caro

Van aquí porque un agente nuevo las necesita en el primer turno. Los doce principios completos,
en [`docs/FILOSOFIA.md`](docs/FILOSOFIA.md).

1. **El repo no es producción.** El HTML horneado decía una cosa y el JavaScript servía otra.
   Verifica la URL o el DOM real antes de afirmar que algo está bien.
2. **Un desglose roto no es una caída.** Antes de diagnosticar una caída de ingresos, mira la caja:
   hubo «no vendo» con 455 pedidos y 319 € en el panel, y el fallo era la etiqueta del tracking.
3. **El doctor miente hasta el primer run bueno.** Arreglar el intérprete de un cron no borra su
   último fallo: hay que esperar la siguiente ejecución o lanzarla a mano.
4. **La caché sirve la versión vieja.** Cloudflare y el navegador se quedan con el asset anterior si
   no cambias su token de versión. Publicar no es desplegar.
5. **El intérprete de un cron va absoluto.** Un nombre pelado (`python3`) es un fallo garantizado el
   día que cambie el `PATH`… y en esta máquina ya cambió.

## Quickstart

Tres caminos, según lo que quieras ver.

**A) Ver el criterio funcionando (sin API key, 30 s):**

```bash
git clone https://github.com/Ntizar/MasterMindPublic.git
cd MasterMindPublic
python3 scripts/demo.py
```

La demo simula el ciclo completo (selección de skill, decisión, receipt con SHA) con similitud de
tokens. Sirve para entender la forma del flujo, no para producción.

**B) Montar el motor de verdad:**

```bash
hermes                       # instala y arranca Hermes
hermes profile list          # perfiles disponibles
cp plantillas/config.yaml ~/.hermes/config.yaml   # y ajusta modelo y proveedor
cp plantillas/SOUL.md ~/.hermes/SOUL.md           # identidad del agente
```

Después: escribe tus primeras skills en `~/.hermes/skills/<categoria>/<nombre>/SKILL.md`, indexa y
programa un cron que haga algo útil esta noche. Detalle en [docs/GUIA-COMPLETA.md](docs/GUIA-COMPLETA.md).

**C) Conectar el mando (opcional):**

El plugin de Conduit se instala sobre el motor y se empareja con la app:

```bash
hermes plugins install kaishi00/hermes-conduit-notifier --enable
hermes gateway restart
hermes conduit-push pair XXXXX-XXXXX
```

Sin app sigues teniendo el motor; con app tienes push, llamadas, tarjetas y voz.

## Mapa del repo

```
agent/skills/            ← skills de ejemplo y las del propio sistema
  sistema/               ← indexar y consultar el catálogo
  utilidades/            ← cuenta-líneas (ejemplo con script)
docs/                    ← arquitectura, filosofía, formato y guía
docs/onboarding/         ← seis capítulos para entenderlo de cero
ejemplos/skills/         ← dos skills de muestra con y sin script
plantillas/              ← SOUL, USER, MEMORY, config y .env de arranque
scripts/                 ← indexar, consultar, sincronizar, doctor, demo
legacy/                  ← andamios retirados, con su motivo (no se borran)
index.html               ← landing publicada en GitHub Pages
sistema/index.html       ← guía visual navegable
```

## Qué cambió respecto a la primera versión

La versión de octubre contaba un sistema que ya no es el que corre: once agentes sobre OpenCode,
un router propio (`router-jev.py`) y un decaimiento de memoria estilo Ebbinghaus. Nada de eso se usa
hoy. El router nunca salió del andamio —lo dice su propio docstring— y el motor actual hace ese
trabajo mejor. Se han movido a [`legacy/`](legacy/README.md) con la explicación, en vez de borrarlos:
un repo que borra su historia no se puede auditar.

## Licencia

MIT — úsalo, modifícalo, móntate el tuyo. Si te sirve, cuéntalo.

Hecho con ❤️ por **David Antizar**.
