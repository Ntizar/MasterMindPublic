# 02 — Arquitectura

## Dos sitios, un sistema

| Dónde | Qué | Rol |
|---|---|---|
| Repo de git | Skills canónicas, notas, plantillas, scripts | **Fuente de verdad** |
| Instalación del motor (`~/.hermes/`) | `SOUL.md`, `config.yaml`, `skills/`, `memories/`, `state.db` | **Ejecución** |

Las skills viven en los dos: el repo es la copia canónica; la instalación es la que el motor carga.
El sync va en **un solo sentido** (repo → instalación) o el catálogo se infla solo.

## Qué hay dentro de la instalación

```
~/.hermes/
├── SOUL.md             identidad del perfil (se lee en un minuto)
├── config.yaml         modelo, proveedor y palancas — la única fuente
├── .env                secretos (nunca al repo)
├── memories/           MEMORY.md (hechos globales) y USER.md (quién eres)
├── skills/             guardia: lo que viaja en cada petición
├── state.db            sesiones, mensajes y búsqueda en el historial
└── profiles/<nombre>/  un agente completo por perfil, con su propia estructura
```

## Un perfil, un contexto

Cada perfil arranca con su SOUL, su memoria y sus skills, y no ve el historial de los demás.
Las rutas del gateway son `/v1` para el principal y `/p/<perfil>/v1` para el resto.

Eso permite tener varios especialistas (contenido, precios, diseño, auditoría…) sin que ninguno
arrastre el contexto de los otros. **El aislamiento es de contexto, no de proceso**: comparten máquina
y disco.

## Stack

- **Hermes Agent** — motor: sesiones, tools, subagentes, cron, gateway, perfiles.
- **Git** — fuente de verdad y backup.
- **Un proveedor compatible con OpenAI** — el modelo vive en `config.yaml`; los scripts leen endpoint
  y clave de `.env`. Nunca hardcodear modelos.
- **ChromaDB** — índice local de las descripciones de skills (`~/.mastermind/chromadb`,
  colección `mastermind-skills`). Va en su propio venv: el `python3` del sistema no lo trae.
- **Conduit** (opcional) — app de iPhone/Watch + plugin que da push, llamadas, tarjetas y voz. Habla
  con el gateway, no con la máquina.

## Por qué no un «agente que lo sabe todo»

Un prompt con 800 dominios dentro pierde precisión, gasta contexto y no se puede auditar. Con skills
indexadas: se cargan 3–5 relevantes por petición, cada una con sus comandos exactos y sus trampas, y
el catálogo puede crecer sin degradar a los demás.

## El coste que gobierna el diseño

| Qué | Coste medido |
|---|---|
| Catálogo entero en el prompt (828) | ~14.200 tokens por petición |
| Guardia sana (15–25) | ~600 tokens por petición |
| Consulta al índice | milisegundos, sólo cuando hace falta |

Por eso existe el *park*: el conocimiento no se borra, se aparca. Ver
`04-skills-y-chromadb.md` y `05-reglas-y-human-loop.md`.
