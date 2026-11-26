# 04 — Skills, índice y park

## Búsqueda por significado, no por nombre

Las skills se consultan con ChromaDB (colección `mastermind-skills`), indexando solo la
**descripción** de cada `SKILL.md`: el orden resultante es el mismo que indexando el documento entero
a un tercio del coste. El modelo de embeddings se fija en la config (`EMBED_MODEL`), nunca en el
código.

```bash
~/.mastermind/venv/bin/python scripts/indexar-skills.py
~/.mastermind/venv/bin/python scripts/consultar-skills.py "cómo monto un visor de datos" --n 5
```

**PITFALL — el intérprete.** El `python3` del sistema no tiene chromadb; el del venv sí. Usa la ruta
absoluta del venv, también dentro de los crons. Un `python3` pelado es un fallo garantizado el día que
cambie el `PATH`.

**PITFALL — el modelo.** Apunta qué modelo de embeddings usaste. Si lo cambias, hay que reindexar
todo: los vectores de dos modelos distintos no se pueden comparar.

**PITFALL — el 403.** Algunos proveedores exigen `User-Agent` de navegador en `urllib`/`requests`
(curl no). Si el indexado devuelve 403 sin más, mira ahí antes que en la clave.

## Los cuatro estados de una skill

| Estado | Dónde | Carga | Para qué |
|---|---|---|---|
| **Guardia** | `~/.hermes/skills/` | Siempre | Núcleo: orquestación, reglas, tu dominio principal |
| **Park** | `~/skills-park/` | Solo si la consulta la trae | Todo lo demás, con su taxonomía intacta |
| **Índice** | `~/.mastermind/chromadb` | — | Puerta de entrada al park |
| **Archivo** | `agent/skills/.archive/` | Nunca | Muertas, con su motivo escrito |

```bash
python3 scripts/rescatar-skill.py <nombre>     # park → guardia
python3 scripts/parkar-skill.py --exceso       # guardia → park (nunca toca el núcleo)
```

Después de cualquier movimiento: **reindexar**. Y después de reindexar, comprobar el tamaño:
`find ~/.hermes/skills -name SKILL.md | wc -l`. Si la guardia pasa de 25, hay deuda de catálogo
aunque el sistema funcione.

## Verificar que el índice está vivo

No basta con que exista la carpeta. Tres comprobaciones en un minuto:

```bash
# 1. ¿Cuántos vectores hay?
python3 - <<'EOF'
import sqlite3, os
c = sqlite3.connect(os.path.expanduser("~/.mastermind/chromadb/chroma.sqlite3"))
print(c.execute("select count(*) from embeddings").fetchone()[0])
EOF

# 2. ¿La búsqueda devuelve algo útil con palabras que no están en la skill?
~/.mastermind/venv/bin/python scripts/consultar-skills.py "no me acuerdo de cómo hago copias" --n 3

# 3. ¿Hay skills en el park que algún cron declare?
python3 scripts/doctor.py     # check cron:skills
```

## Memoria por especialista

Una skill con estado acumulativo guarda su memoria de dominio en
`agent/skills/<dominio>/<skill>/references/estado-<tema>.md`, comiteada con la skill. La memoria del
agente (`memories/`) es global y del usuario; la del especialista es del dominio y viaja con él. Lo
que se duplica en las dos, sobra en una.

## Ciclo de vida

Dos vías de entrada: el trabajo directo (un dominio que se repitió dos veces) y el scout nocturno, que
propone candidatas desde fuentes externas. En los dos casos la puerta es la misma: **se destila y se
adapta, no se traduce entero**; se sustituyen las herramientas del arnés original por las que existen
de verdad aquí; y no entra nada que no pase el lint y quede indexado.

Y una regla de retirada: sin uso en seis semanas y sin cron que la declare ⇒ `.archive/` con una línea
de motivo. Resucitarla es moverla de vuelta y reindexar.
