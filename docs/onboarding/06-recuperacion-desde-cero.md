# 06 — Recuperación desde cero

Si se pierde la máquina, el sistema se reconstruye desde el repo. Orden exacto:

1. **Instalar el motor** (Hermes Agent) y clonar el repo:
   `git clone https://github.com/Ntizar/MasterMindPublic.git ~/Projects/MasterMind`
2. **Crear el venv del índice** (el `python3` del sistema no trae chromadb):
   `python3 -m venv ~/.mastermind/venv && ~/.mastermind/venv/bin/pip install "chromadb>=0.5,<1.0"`
3. **Sincronizar identidad y memorias**: `SOUL.md` → `~/.hermes/SOUL.md`; las skills canónicas →
   `~/.hermes/skills/`; `MEMORY.md` y `USER.md` → `~/.hermes/memories/`.
4. **Configurar `.env`** con `OPENAI_BASE_URL` y `OPENAI_API_KEY` de tu proveedor, y el modelo en
   `config.yaml`. Los secretos **no** viven en el repo, por diseño.
5. **Indexar**: `~/.mastermind/venv/bin/python scripts/indexar-skills.py --reset`.
6. **Gateway**: instalarlo y arrancarlo (`hermes gateway status` para comprobar). Los crons se activan
   con el gateway.
7. **El mando** (opcional): emparejar la app con `hermes conduit-push pair XXXXX-XXXXX`, o configurar
   el canal de mensajería que uses. El secreto va al `.env`, nunca al repo.
8. **El vigía**: registrar el proceso externo que revive el gateway si muere (ver
   `03-operacion-diaria.md`). Sin él, un fallo a las 3:00 dura hasta que lo notes.
9. **Verificar**: `python3 scripts/doctor.py` (todo en verde) y `python3 scripts/test-doctor.py`.

Con eso queda idéntico: skills, memorias de dominio (viajan dentro del repo), crons y búsqueda
semántica operativos.

## Qué NO se recupera del repo (y es intencional)

- Secretos (`.env`) — se regeneran a mano.
- Cachés locales (`~/.mastermind/chromadb`) — se reconstruye con `--reset`.
- Estado efímero de sesiones y locks.
- Lo que nunca se commiteó: si no está en el repo, no existía.
