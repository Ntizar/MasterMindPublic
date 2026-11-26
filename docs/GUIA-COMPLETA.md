# Guía completa — monta tu MasterMind desde cero

De nada a un agente que trabaja de noche. Tiempo real: 2–4 horas la primera vez, y la mayor parte se
va en decidir tus dominios, no en instalar.

> Si solo quieres ver de qué va, salta al paso 0-B: la demo funciona en 30 segundos y sin API key.

---

## 0-A. Qué vas a montar (y qué no)

| Pieza | Qué es | ¿Obligatoria? |
|---|---|---|
| Motor | Hermes Agent: perfiles, sesiones, tools, subagentes, cron | Sí |
| Catálogo | Skills en markdown + índice semántico | Sí |
| Criterio | SOUL, reglas, notas y receipts | Sí |
| Mando | App Conduit + plugin de notificaciones | No, pero es lo que lo hace usable desde el móvil |

No vas a montar «un orquestador que delega en once agentes». El motor ya trae subagentes y perfiles;
lo que falta es el conocimiento y las reglas. Eso es lo que hay en este repo.

## 0-B. Demo sin instalar nada

```bash
git clone https://github.com/Ntizar/MasterMindPublic.git
cd MasterMindPublic
python3 scripts/demo.py
```

Simula el ciclo completo —selección de skill, decisión, receipt con SHA— usando similitud de tokens.
No usa API ni ChromaDB: sirve para entender la forma del flujo, no para producción.

---

## 1. Requisitos

| Necesitas | Notas |
|---|---|
| **Hermes Agent** | El motor. Trae gateway, cron, sesiones, subagentes y tools |
| **Python 3.11+** | Para los scripts del catálogo (indexar, consultar, doctor) |
| **git** + cuenta de GitHub | El repo es la fuente de verdad y el backup de la memoria |
| **Una API compatible con OpenAI** | `base_url`, `api_key`, un modelo de chat y uno de embeddings |
| ChromaDB | Búsqueda semántica. Va en un venv propio, no en el `python3` del sistema |

---

## 2. Estructura que vas a construir

```
MasterMind/
├── agent/
│   ├── skills/            ← tus skills: una carpeta por dominio (SKILL.md)
│   ├── MEMORY.md          ← hechos que aplican a cualquier sesión
│   └── USER.md            ← quién eres y cómo te gusta trabajar
├── notes/                 ← historia fechada: qué pasó y con qué prueba
├── scripts/               ← indexar, consultar, sincronizar, doctor, demo
├── plantillas/            ← SOUL, config, .env de arranque
└── legacy/                ← lo retirado, con su motivo
```

No la inventes a medias: cópiala y ve llenándola.

---

## 3. Instala el motor

1. Instala Hermes Agent siguiendo su documentación oficial.
2. Copia las plantillas:

```bash
cp plantillas/SOUL.md     ~/.hermes/SOUL.md        # identidad (edítala, es lo que más renta)
cp plantillas/config.yaml ~/.hermes/config.yaml    # ¡edita proveedor y modelo!
cp plantillas/USER.md     ~/.hermes/memories/USER.md
cp plantillas/MEMORY.md   ~/.hermes/memories/MEMORY.md
```

3. Secretos, solo en `.env` (**nunca** al repo):

```bash
cp plantillas/.env.example ~/.hermes/.env
# base_url, api_key, y opcionalmente el token de Telegram o el emparejamiento de Conduit
```

4. Comprueba que responde antes de seguir:

```bash
hermes profile list     # debe listar al menos el perfil principal
hermes cron list        # debe responder, aunque esté vacío
```

---

## 4. Personaliza la identidad (30 min, lo que más renta)

Abre `SOUL.md` y responde por escrito:

- **¿Quién es el agente?** Nombre, propósito, tono. Sin esto, cada sesión empieza de cero.
- **¿Cómo está hecho el sistema?** Motor, repositorio, proveedor, índice.
- **¿Qué reglas no se saltan?** Las 12 de `docs/FILOSOFIA.md` son buen punto de partida.
- **¿Cuándo debe parar y preguntar?** Cambios críticos: dinero, seguridad, algo irreversible.
- **¿Cómo circula el conocimiento?** Skill / memoria / nota. Si no lo defines, todo acaba en memoria.

> Regla de oro: si te descubres repitiendo una instrucción por tercera vez, no es una instrucción —
> es una línea que falta en `USER.md` o en `SOUL.md`.

Un SOUL útil se lee en un minuto. Si ocupa más, es un reglamento y nadie lo va a leer.

---

## 5. Crea tus primeros skills

Empieza con **5–10 skills de tus dominios reales**, no con 200. Mira `ejemplos/skills/` y
`docs/FORMATO-SKILLS.md`.

```bash
mkdir -p ~/.hermes/skills/mi-dominio/mi-skill
$EDITOR ~/.hermes/skills/mi-dominio/mi-skill/SKILL.md
```

Un skill sirve si tiene cuatro cosas:

1. **Trigger claro** en la descripción (≤60 caracteres, en una frase, con el «cuándo»).
2. **Pasos numerados con comandos literales**, no «cómo se hace en general».
3. **Pitfalls** que ya te has comido, con el síntoma exacto.
4. **Verificación**: cómo saber que funcionó.

Un skill sin verificación es una opinión.

---

## 6. Indexa y activa la búsqueda por significado

```bash
python3 -m venv ~/.mastermind/venv
~/.mastermind/venv/bin/pip install "chromadb>=0.5,<1.0"

export OPENAI_BASE_URL="https://tu-proveedor.example/v1"
export OPENAI_API_KEY="..."
export EMBED_MODEL="tu-modelo-de-embeddings"

~/.mastermind/venv/bin/python scripts/indexar-skills.py
~/.mastermind/venv/bin/python scripts/consultar-skills.py "mapas 3D"
```

Dos avisos que cuestan una tarde:

- **Apunta el modelo de embeddings** que uses. Si lo cambias después, hay que reindexar entero.
- **Usa el intérprete del venv, con ruta absoluta.** El `python3` del sistema no tiene chromadb y el
  error parece un problema del índice cuando es del intérprete.

Verificar que de verdad funciona: pide algo con palabras distintas a las de la skill y comprueba que
sale en el top 5. Si solo encuentra con las palabras exactas, no está indexando, está coincidiendo.

---

## 7. Separa guardia de park (esto es el paso que casi nadie hace)

Con 30 skills todo cabe en el prompt. Con 300, no. El presupuesto medido: **828 skills ≈ 14.200
tokens en cada petición**; una guardia de 15–25 skills ≈ 600.

| Estado | Qué entra | Regla |
|---|---|---|
| Guardia | Núcleo: orquestación, reglas, GitHub, código, tu dominio principal | Se instala en `~/.hermes/skills/` |
| Park | Todo lo demás, con su taxonomía intacta | Vive en `~/skills-park/` y se busca por significado |
| Archivo | Muertas con motivo escrito | `.archive/`, fuera del índice |

```bash
# park → guardia (cuando una skill se usa dos veces)
cp -r ~/skills-park/<nombre> ~/.hermes/skills/<categoria>/

# guardia → park (lo que no es núcleo)
mv ~/.hermes/skills/<categoria>/<nombre> ~/skills-park/

# reindexar SIEMPRE después de mover
~/.mastermind/venv/bin/python scripts/indexar-skills.py
```

---

## 8. Sincroniza repo ↔ instalación

Los skills viven en dos sitios: tu repo (fuente de verdad) y la carpeta que carga el motor.

```bash
python3 scripts/sync-skills.py --dry   # ver qué cambiaría
python3 scripts/sync-skills.py         # aplicarlo
```

Que el sync vaya en **un solo sentido** (repo → instalación) y nunca re-infla el catálogo. Un sync
bidireccional silencioso es la forma más rápida de acabar con 146 skills en guardia sin saber cómo.

---

## 9. Automatiza: los tres crons que cambian el juego

| Cron | Cuándo | Modo | Qué hace |
|---|---|---|---|
| **Doctor** | diario | `no-agent` | Salud de repo, índice, crons y gateway. Avisa si algo se desvía |
| **Digest** | diario, de madrugada | agente | Destila el día en una nota. La mañana empieza leyendo, no re-explicando |
| **Backup** | diario | `no-agent` | Commit y push del repo. Sin push, tu memoria vive en un solo disco |

Después, añade los de tu oficio (contenido, precios, despliegues). Reglas que no se negocian:

- **Intérprete absoluto** en el comando del job.
- **`no-agent` por defecto**: un script entrega su salida sin gastar modelo.
- **`[SILENT]`** como primera línea cuando no hay nada que contar.
- **Ningún cron declara una skill del park.** Si lo hace, arranca sin sus reglas y no avisa.

---

## 10. (Opcional) Conecta el mando

El plugin de Conduit convierte el motor en algo que puedes usar desde el móvil: push, llamadas,
tarjetas, voz y aprobaciones.

```bash
hermes plugins install kaishi00/hermes-conduit-notifier --enable
hermes gateway restart
hermes conduit-push pair XXXXX-XXXXX     # el código lo genera la app
```

Si tienes varios perfiles, empareja cada uno por separado y reinicia también su gateway. Sin app
sigues teniendo el motor; con app tienes el mando.

---

## 11. Verifica que el sistema está sano

```bash
python3 scripts/doctor.py                # informe legible
python3 scripts/doctor.py --json         # para automatizar
python3 scripts/test-doctor.py           # el doctor también se testea, inyectando fallos
python3 scripts/skills-nunca-usados.py   # candidatas a archivo
```

Un sistema que no se vigila a sí mismo se degrada en semanas. El doctor no es un adorno: es el que
detecta que un cron lleva tres días arrancando sin sus skills.

---

## 12. Reposición desde cero

El escenario que casi nadie prepara: *se rompe todo, ¿cómo lo levanto?* Está en
`docs/onboarding/06-recuperacion-desde-cero.md`. Léelo hoy, no el día que lo necesites.

---

## Errores de novato (los que ya se han cometido aquí)

1. **Duplicar la configuración.** Dos `config.yaml` que divergen en silencio → comportamiento
   distinto según quién lo lea. Una fuente por tema.
2. **Documentar lo que no existe.** Un README que promete piezas no implementadas envenena el
   sistema: el siguiente que lo lea construirá sobre aire.
3. **Escribir cifras a mano.** Todo número que se pueda medir se mide y se cita con su comando y su
   fecha; si no, envejece el mismo día. Describe capacidades, no recuerdos.
4. **Dejar que el aprendizaje automático escriba sin puerta.** Todo lo que entra solo necesita
   revisión o cuarentena.
5. **Confundir el backup con la verdad.** Y confundir el repo con producción: lo que se sirve se
   verifica en la URL, no en el fichero.
