# Declaración de uso de Inteligencia Artificial

Práctica: ciclo básico DevOps con GitHub Actions — Universidad de León, curso 2026–2027.
Repositorio: `dwinfcc/practica1-actions-devsecops`

## 1. Herramientas y modelos

| Herramienta | Modelo | Uso |
|---|---|---|
| Claude (claude.ai, app de escritorio) | Claude Opus 5.5 (Anthropic) | Asistente conversacional durante las fases 3 y 4 |

En algunas respuestas, el asistente consultó la documentación oficial de GitHub sobre rulesets y clonó el repositorio público para comprobar su estado. No tuvo permisos de escritura sobre el repositorio: todos los commits, PR, merges y cambios de configuración los hice yo.

## 2. Finalidad

- **Comprensión de Git:** qué hace `git switch -c`, cómo funcionan los tags y cómo se suben.
- **Configuración de GitHub:** crear un ruleset que proteja `main` y exija el check `test` (extensión de la diapositiva 11).
- **Depuración de YAML:** revisión de `release.yml` antes de subirlo.
- **Seguimiento de la práctica:** comprobar si el estado del repositorio correspondía a la diapositiva en la que estaba y qué pasos faltaban.
- **Documentación:** borrador de este archivo.

No usé IA para escribir `robot.py`, `test_robot.py` ni `ci.yml`, que provienen del enunciado.

## 3. Prompts

### Prompt principal

Adjunté el PDF del enunciado y escribí:

> estoy haciendo esto sobre el repo https://github.com/dwinfcc/practica1-actions-devsecops
> ya estoy en la diapo 13. estoy sobre la rama main, en local. Ayudame a continuar resolviendo consultas.


### Resto de consultas (resumidas)
 
- **Git:** qué hace `git switch -c` y cómo crear y subir el tag.
- **Protección de `main`:** cómo crear el ruleset. Corrigió el nombre del check: había puesto el del workflow y debía ser el del job, `test`.
- **`release.yml`:** revisión de mi versión, en la que detectó sangría incorrecta y comillas tipográficas.
- **Flujo:** pasos tras el PR y confirmación de que el README va por PR.
- **Este documento:** borrador.
 
**Patrón de uso:** usé la IA sobre todo para resolver dudas puntuales mientras avanzaba y para que me revisara el trabajo, más que para generar código. Las consultas fueron de tres tipos:
 
- conceptos de Git y GitHub;
- validación con capturas de pantalla de lo que estaba configurando;
- comprobación de si el estado del repositorio era el correcto antes de pasar a la siguiente fase.


## 4. Validación humana

- **Fallo provocado:** cambié el umbral a `distance > 0.1` y vi en GitHub Actions que el test `test_boundary_distance` fallaba en el PR #2. Restauré `distance > 0.5` y comprobé que el PR pasaba antes del merge.
- **Ruleset:** comparé el nombre del check en la lista de checks de un PR real (`test`) con el configurado en el ruleset.
- **`release.yml`:** comparé el archivo con las diapositivas 12 y 13 y lo integré mediante el PR #3, con el check `test` en verde.
- **Entrega:** [completar tras crear `v1.0.0`: ejecución de *Continuous Delivery*, pruebas superadas y contenido de `robot-demo.tar.gz` comprobado con `tar -tzf`].
- **Revisión de este documento:** revisé que cada consulta y resultado corresponde a lo ocurrido realmente.