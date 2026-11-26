# legacy — lo que se retiró, y por qué

En este repo no se borra: se aparta con su motivo. Un repo que borra su historia no se puede auditar,
y la siguiente persona repite el mismo error.

| Pieza | Qué era | Por qué está aquí |
|---|---|---|
| `router-jev.py` | Router propio que clasificaba la consulta y decidía «ejecutar / delegar / escalar», con Jev como segunda opinión | **Nunca salió del andamio.** Su propio docstring lo dice: no consultaba ChromaDB ni llamaba a Jev, solo simulaba la decisión con similitud de tokens. El motor actual delega de verdad |
| `ebbinghaus-decay.py` | Decaimiento de memoria tipo Ebbinghaus: puntuar notas y skills por antigüedad para archivar lo obsoleto | La memoria del motor ya tiene presupuesto y consolidación; el decaimiento por fecha archivaba cosas útiles y conservaba ruido reciente |

## Qué se usa en su lugar

- **Decidir cuánto trabajo echarle** → la regla del `README.md` (1-3 pasos directo, 3 repetidos un
  script, +8 llamadas o dos frentes se delega antes de empezar). Sin script intermedio.
- **Encontrar el conocimiento** → ChromaDB sobre las descripciones de las skills
  (`scripts/consultar-skills.py`), no un router de tokens.
- **Podar el catálogo** → uso real (`scripts/skills-nunca-usados.py`) + `.archive/` con motivo.

## Si quieres resucitar algo

Mover el fichero de vuelta a `scripts/`, arreglar lo que promete y añadir su verificación. Un script
que solo imprime una decisión no es una herramienta: es una demostración.
