# C2 · Web — Tarea

**Entrega: sábado 2 de enero de 2027, 23:59.** Entrega la URL de tu blog por el canal del curso.

La tarea tiene dos partes: montas un blog propio y publicas en él la documentación de tu resolución de los dos CTF de la lección, siguiendo los pasos de la clase.

## 1 · Monta tu blog en GitHub Pages

GitHub Pages publica un sitio estático gratis desde un repositorio. Lo usarás como tu blog de writeups.

Guías oficiales:

- Qué es y cómo empezar: [pages.github.com](https://pages.github.com/)
- Crear el sitio paso a paso: [Creating a GitHub Pages site](https://docs.github.com/es/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- Blog con temas (Jekyll): [GitHub Pages con Jekyll](https://docs.github.com/es/pages/setting-up-a-github-pages-site-with-jekyll)

Mínimo para esta parte:

1. Crea un repositorio público llamado `tuusuario.github.io`.
2. Añade un `index.md` (o `index.html`) con tu nombre y el título del blog.
3. Activa Pages en Settings → Pages y elige un tema.
4. Comprueba que carga en `https://tuusuario.github.io`.

Entregable: la URL pública del blog, funcionando.

## 2 · Documenta CTF1 · Juice Shop

Levanta Juice Shop y resuelve los retos siguiendo el [walkthrough de CTF1](ctf1-juice-shop.md). Cubre los cuatro:

- **Score Board** (ruta oculta), **SQLi: Login Admin**, **XSS: DOM XSS**, **IDOR: View Basket**.

Cada reto, en tus palabras:

- Objetivo.
- Pasos reproducibles: el payload o la petición exacta que usaste.
- Una captura **tuya** del resultado en tu instancia.
- La deducción: por qué funciona, no solo qué tecleaste.

## 3 · Documenta CTF2 · WebGoat

Igual con el [walkthrough de CTF2](ctf2-webgoat.md):

- **IDOR** (perfil por id) y **JWT** (crackear el secreto y re-firmar `admin:true`).

Mismo formato: objetivo, pasos, captura propia, deducción.

## 4 · Qué entregar

- La URL del blog con los writeups publicados.
- Un writeup por cada CTF (o uno por familia), con los cuatro puntos: objetivo, pasos, captura, deducción.
- Si algún paso difiere de la lección (otra versión de la app), anótalo: eso cuenta a favor.

## 5 · Rúbrica

| Criterio | Peso |
|---|:--:|
| Blog montado y accesible | 20% |
| CTF1 documentado (los 4 retos) | 30% |
| CTF2 documentado (IDOR y JWT) | 30% |
| Deducciones con tus palabras (el "por qué") | 20% |

Se valora que expliques **por qué** funciona cada ataque. Copiar y pegar la lección no cuenta; las capturas deben ser tuyas.

## 6 · Reglas

- Todo sobre **tus instancias locales** del lab (Docker en tu máquina). Nunca sobre sistemas ajenos ni en producción.
- Texto y capturas propios.
- Si lo necesitas, antes de los CTF pasa por los [mini-labs](mini-labs.md) y repasa los [conceptos](conceptos.md).
