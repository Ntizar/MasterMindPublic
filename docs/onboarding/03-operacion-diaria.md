# 03 — Operación diaria

## Comandos clave

```bash
export MM_PY=~/.mastermind/venv/bin/python     # el que tiene chromadb

$MM_PY scripts/consultar-skills.py "consulta" --json   # búsqueda por significado
$MM_PY scripts/indexar-skills.py [--reset]             # reindexar tras crear o mover skills
python3 scripts/doctor.py                              # salud del sistema
python3 scripts/test-doctor.py                         # el doctor también se testea
python3 scripts/skills-nunca-usados.py                 # candidatas a archivo
hermes cron list                                       # jobs, último estado y entrega
```

## El doctor

`doctor.py` comprueba, como mínimo: gateway vivo, cada cron (fallo, entrega caída, sin disparar),
índice sincronizado con el disco, guardia completa y **crons que declaran skills no instaladas**.

`test-doctor.py` lo valida inyectando fallos reales en sandboxes aislados y verificando que los
detecta. Ejecutarlo tras tocar `doctor.py`: un doctor que no se testea es un adorno que da buenas
noticias.

> **Pitfall histórico**: un check de crons leía una ruta que nunca existió, así que pasaba los jobs en
> verde mientras las entregas estaban muertas. Y `last_status` miente hasta la siguiente ejecución:
> arreglar un cron no borra su último fallo, hay que esperar o lanzarlo a mano.

## Gateway, crons y el vigía externo

Los crons viven si el gateway está vivo. Comprobar:

```bash
hermes gateway status
```

**Si el gateway muere**, lo revive un vigía que corre **fuera** del gateway: un cron del propio motor
no puede vigilar al proceso que lo ejecuta. Al relanzarlo, el vigía comprueba que la entrega funciona
de verdad (no solo que el proceso responde) y avisa si el canal está roto.

> **Lección**: un token de bot revocado tumbó el gateway al arrancar y dejó todos los crons sin
> entregar durante horas, sin que nada avisara. Hoy lo cubren el check de entrega, los checks `cron:*`
> y el vigía. Un fallo que no se ve no es un fallo: es una sorpresa con fecha.

## Reglas de git

- Si un push se rechaza con «fetch first»: `git pull --rebase origin main && git push`. Nunca merge
  ni force.
- Commits atómicos y en castellano.
- Lo que no está commiteado no existe; y lo que está en el repo **no** es necesariamente lo que se
  está sirviendo. Se verifica en la URL.
