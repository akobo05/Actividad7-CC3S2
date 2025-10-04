# Actividad 7: Explorando Estrategias de Fusión en Git


### A) Evitar (o no) --ff

> **Pregunta:** ¿Cuándo evitarías `--ff` en un equipo y por qué?

Dado que la mayoría de los equipos requieren un registro claro y conciso del repositorio, es importante documentar el seguimiento de cada rama y cada combinación. Además, dado que se trabaja en equipo, esto implicaría el progreso simultáneo del proyecto, lo que podría generar conflictos al hacer merge. Por lo tanto, realizar --ff solo retrasaría la resolución de conflictos entre colaboradores.

---

### B) Trabajo en equipo con --no-ff

> **Pregunta 1:** ¿Qué ventajas de trazabilidad aporta?

Es útil para hacer un resumen cuando se crea el merge con un commit.

> **Pregunta 2:** ¿Qué problemas surgen con exceso de merges?

Al observar el historial de commits, existe trazabilidad difusa.
---

### C) Squash con muchos commits

> **Pregunta 1:** ¿Cuándo conviene?

Es conveniente cuando los commits de una rama son irrelevantes o no están organizados para el resto de los colaboradores.

> **Pregunta 2:** ¿Qué se pierde respecto a merges estándar?

Se pierde la trazabilidad de los commits en una rama, es decir, se realiza un "resumen" de los commits.

---

### Conflictos reales con no-fast-forward

> **Pregunta 1:** ¿Qué pasos adicionales hiciste para resolverlo?

Abrí el archivo que Git marcó con un conflicto.

Edité el contenido manualmente para eliminar los marcadores de Git (<<<<<<<, =======, >>>>>>>) y dejar la versión final del código.

Guardé el archivo con los cambios resueltos.

Marqué el conflicto como resuelto usando el comando git add .

Completé la fusión ejecutando git commit para crear el merge commit.

> **Pregunta 2:** ¿Qué prácticas (convenciones, PRs pequeñas, tests) lo evitarían?

Que en un proyecto, cada colaborador se ocupe de segmentos específicos e independientes y, si no es así, que haya la comunicación necesaria entre ellos.

---

### Comparar historiales tras cada método

> **Pregunta 1:** ¿Cómo se ve el DAG en cada caso?

El Directed Acyclic Graph (DAG) se ve diferente para cada estrategia de fusión:

* **Fast-forward:** El historial es una línea recta y singular. Como la rama principal solo sigue adelante, no hay bifurcaciones que se puedan ver.
* **No-fast-forward:** Se genera una "burbuja" o rama en el historial. Es evidente cómo una rama se separa de la línea principal y luego vuelve a unirse a ella por medio de un "merge commit" con 
dos padres.

* **Squash:** La línea de historia principal sigue un camino recto, parecido al del avance rápido. No obstante, la rama de funcionalidad permanece como una rama separada y su historial no se vincula con la línea principal.
> **Pregunta 2:** ¿Qué método prefieres para: trabajo individual, equipo grande, repos con auditoría estricta?

Para el trabajo individual, es apropiado utilizar merge--ff dado que es más fácil y porque solo una persona está trabajando; por lo tanto, no hay objetivos que puedan divergir. En equipos grandes, sería preferible emplear merge--no-ff debido a su mejor trazabilidad y organización en relación con las ramas generadas por los colaboradores. Por último, para la auditoría, merge --squash sería más eficaz, pues permite una lectura más precisa de lo que sucede en cada commit. 

---

### Revertir una fusión

> **Pregunta 1:** ¿Cuándo usar `git revert` en vez de `git reset`?

Se emplea revert para mostrar a los demás colaboradores quién está haciendo el cambio y por qué, porque al eliminar ramas puede suponer un inconveniente para aquellos que estaban trabajando en esa rama y no hay trazabilidad.

> **Pregunta 2:** ¿Impacto en un repo compartido con historial público?

El impacto es evidente porque al deshacer un merge o un commit, se pierde información que puede ser útil para otros programadores.

---