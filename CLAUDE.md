# CLAUDE.md — guía para trabajar en este repositorio

Sitio de walkthroughs de CTF en español, hecho con MkDocs Material. El contenido
fuente está en `docs/`; la salida (`site/`) la genera MkDocs, está ignorada por git
y no se edita a mano.

## Rama de trabajo y publicación

Trabaja en `main` (rama única). Al hacer push a `main`, un workflow de GitHub Actions
(`.github/workflows/deploy.yml`) construye el sitio y lo publica en `gh-pages`. El sitio
público refleja `main` en uno o dos minutos.

## Verificación antes de commitear

Para cambios de contenido, comprueba que el sitio construye sin enlaces rotos:

```bash
NO_MKDOCS_2_WARNING=1 mkdocs build --strict
```

## Estructura de las páginas (obligatorio)

En las páginas de `docs/`, las subsecciones van numeradas. Sigue el formato que ya
usan las páginas de Layover: `## 0.1 · La VPN`, `## 1.2 · Enfoque`. Si una
subsección tiene apartados propios, se numeran un nivel más: `### 0.1.1 · ...`.
El título de la página (`#`) no lleva número de subsección.

Las páginas que no son una etapa (índices, conceptos, tarea, páginas de C2) numeran
desde 1: `## 1 · ...`, `### 1.1 · ...`. Si el título ya tenía un separador `·`, se
cambia por dos puntos: `## 3 · SQLi: Login Admin`.

Al renumerar cambian las anclas de los títulos: revisa los enlaces `pagina.md#ancla`.

## Estilo de redacción (obligatorio)

Español, registro neutro y sobrio, tono técnico. El objetivo es que el texto no
suene a IA. Reglas:

- Escribe directo y plano. Di cada cosa una vez; no la reformules entre paréntesis.
- Nada de relleno motivacional ni de "coach" ("ahí está el aprendizaje", "la
  pregunta de oro", "tú puedes", "suerte", "a por ello"). Informa, no animes.
- Sin anglicismos si existe la palabra en español (onboarding → introducción,
  highlight → resaltar). Los términos técnicos establecidos se quedan: flag,
  payload, hash, sniffing, shell.
- Sin metáforas, analogías ni frases hechas ("te suena a chino", "el bisturí",
  "vivir de la tierra", "la aguja en el pajar", "un guiño del diseñador") salvo
  que sean un término técnico real.
- Enfatiza con moderación: negrita solo para el término clave la primera vez que
  aparece. Sin cursiva decorativa ni mayúsculas para dar énfasis.
- Evita el guion largo (—) como pausa dramática; usa punto, coma o dos puntos.
- Evita la cadencia de "regla de tres" (tres adjetivos o cláusulas seguidas).
- Frases cortas y declarativas. Si una oración pasa de unas 25 palabras, pártela.
- Sin emoji ni iconos decorativos, incluidos los shortcodes `:material-*:`. Usa
  texto. Las flechas (`→`, `←`) sí se permiten como notación técnica. No cierres
  secciones con frases-resumen inspiradoras.

Ninguna regla elimina el tono por completo: revisa el resultado antes de dar algo
por terminado.

## Modos de trabajo

Este repositorio se trabaja en dos modos. El modo lo fija el instructor con una frase
corta y se mantiene durante toda la sesión. Si no se indica ninguno, el modo por
defecto es confección. Las reglas de las secciones anteriores (rama, verificación,
numeración, estilo) son la base común: rigen en ambos modos.

Disparadores:

- `modo confección` (o `modo clase`): entra en modo confección.
- `modo repaso`: entra en modo repaso.
- `volvamos a la rama principal`: dentro de repaso, cierra una ramificación y vuelve
  al hilo de la clase.

El agente indica en qué modo está cuando se le pregunta y cambia de modo solo cuando
el instructor lo pide.

### Modo confección

Se usa al preparar una clase. Cada clase es un tema de hacking específico y gira en
torno a unos CTF de nivel intermedio.

- El instructor elige los CTF y el nivel. El agente no los decide; puede sugerir
  candidatos si se le pide.
- Al entrar en el modo, el agente confirma qué CTF y qué nivel son el centro de la
  clase.
- A partir de esa elección, el agente propone en el chat el mapa de conceptos
  necesarios y el orden de estudio: primero los conceptos, luego los CTF. Espera la
  aprobación del instructor antes de escribir nada.
- Aprobado el mapa, el agente lo vuelca a las páginas de `docs/`, siguiendo la
  numeración y el estilo de las secciones anteriores. No se usa un archivo intermedio.
- Editar `docs/` es el trabajo normal de este modo.

### Modo repaso

Se usa cuando el instructor repasa una sesión ya escrita para aprenderla.

- Al entrar, el agente toma la página o la sesión que el instructor indique y lo guía
  por ella en orden, punto por punto, esperando dudas en cada punto.
- Ante una duda, el agente abre una ramificación y profundiza tanto como haga falta.
  Sigue en esa ramificación hasta que el instructor diga `volvamos a la rama
  principal`.
- Al volver a la rama principal, el agente hace dos cosas: muestra un resumen breve
  para refrescar dónde quedó el hilo y, si lo amerita, explica cómo lo corregido o
  inspeccionado en la ramificación ayuda a entender el siguiente punto.
- En este modo el agente solo lee y explica. No edita `docs/` por su cuenta.

Correcciones en modo repaso:

- Si el agente detecta algo corregible, lo plantea en el momento, de forma breve.
- La decisión es del instructor, entre tres opciones: implementar la corrección ahí,
  aplazarla o rechazarla. El agente no aplica ninguna corrección sin una orden
  explícita.
- Las correcciones aplazadas se registran en `MEJORAS.md`, en la raíz del repo. Ese
  archivo no se commitea (está en `.gitignore`). Los pendientes van arriba. Cuando una
  corrección se implementa, se tacha (`~~así~~`) y se mueve a una sección "Hecho" con
  la fecha. Así la parte de arriba muestra solo lo que queda pendiente.
