# 01 — Qué es esto

No es un agente. Es **la forma de montar un agente**. El motor (Hermes) ya sabe ejecutar, delegar y
programar; lo que no trae es lo tuyo: qué sabe hacer, qué hace solo y qué no se permite.

## Las tres piezas

| Pieza | Qué pone | Dónde vive |
|---|---|---|
| **Motor** | Perfiles, sesiones, tools, subagentes, cron, gateway | Una máquina encendida 24/7 |
| **Mando** | Chat, voz, tarjetas, aprobaciones, llamadas | El móvil (Conduit) o la terminal |
| **Criterio** | Skills, reglas, memoria, notas, receipts | Un repo de git |

La confusión habitual es llamar «MasterMind» al motor. No lo es: si mañana cambias de motor, el
criterio sigue valiendo; si pierdes el criterio, el motor se queda en un chatbot simpático.

## Principios

1. **No se reimplementa lo que el motor ya trae.** Subagentes, perfiles y cron son nativos.
2. **GitHub como fuente de verdad.** Markdown plano, sin wikilinks ni lock-in.
3. **Skills sobre agentes.** Un procedimiento escrito vale más que un personaje con nombre.
4. **Bajo demanda.** El conocimiento no se precarga entero: se busca por significado.
5. **Human loop en lo crítico.** Diff visible y ✅ antes de publicar, gastar o borrar.
6. **Aprendizaje continuo.** Cada sesión deja memoria, nota o skill; casi nunca las tres.
7. **Idioma único.** El que sea, pero uno.
8. **Una fuente por tema.** Lo duplicado es la semilla de la mentira documental.

## Cómo decide cuánto trabajo echarle

Ya no hay cuatro niveles ceremoniales. Hay una regla:

| Situación | Qué hace |
|---|---|
| 1–3 pasos mecánicos | Los hace él, directo |
| 3 pasos mecánicos repetidos | Los convierte en un script |
| Más de ~8 llamadas, o dos frentes independientes | Delega con `delegate_task` **antes** de empezar |
| Trabajo largo que debe sobrevivir a la sesión | Workstream de fondo o cron |
| Un dominio con voz y memoria propia | Un perfil aparte |

El criterio de verdad: *lo que no quepa en el hilo principal, no entra*. Un subagente tiene contexto
desechable; tu conversación, no.

## Atribución

«Hecho con ❤️ por David Antizar». El autor pone la dirección y el gusto; el agente pone las manos y
las pruebas.
