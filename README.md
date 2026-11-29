# CTF Walkthroughs

Colección de walkthroughs de CTF en español, centrados en el razonamiento (no solo los comandos) y
organizados por tácticas MITRE ATT&CK.

**Contenido del curso:** https://ollerenac-uni.github.io/ctf-walkthroughs/

## Contenido

- **C1 · Introducción a CTFs** — máquina Layover (HackTheBox): setup, recon, network sniffing,
  explotación, acceso a credenciales, movimiento lateral y escalada a root.
- **C2 · Web** — OWASP Juice Shop y WebGoat: SQLi, XSS, APIs (JWT/IDOR).

C3 a C8 (Criptografía, Forense, Reversing, Pwn, Hardware, Simulacro): próximamente.

## Desarrollo local

Requiere Python 3. El contenido fuente está en `docs/`.

```bash
pip install mkdocs-material
mkdocs serve
```

Abre http://127.0.0.1:8000 para previsualizar mientras editas.

## Publicación

Al hacer push a `main`, un workflow de GitHub Actions (`.github/workflows/deploy.yml`) construye el
sitio y lo publica en GitHub Pages. El sitio refleja `main` en uno o dos minutos.
