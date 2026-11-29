# CTF Walkthroughs

Colección de walkthroughs centrados en cómo se construye la solución de una CTF: el razonamiento
(razonar, deducir, probar, concluir, repetir), no solo la lista de comandos. Cada entrada documenta
una CTF por su cadena de deducciones.

!!! info "Cómo leer este sitio"
    Cada CTF vive en su propia sección (menú de arriba). Dentro, el **Setup** (cómo recibes tu
    plataforma de ataque) se separa del **juego deductivo**, organizado por **tácticas MITRE ATT&CK**.

## 1 · Programa del curso

| Clase | Categoría | CTF | Plataforma | Enfoque | Conceptos | Estado |
|---|---|---|---|---|---|---|
| C1 | **[Introducción](layover/index.md)** | <abbr title="Layover es un CTF boot2root que cruza varias categorías: recon, network sniffing, RCE web, acceso a credenciales, movimiento lateral y privesc.">Layover</abbr> | HTB | VPN, nmap, recon, network sniffing | [Conceptos](layover/conceptos.md) | Setup → Táctica 2 · tarea |
| C2 | **[Web](c2-web/index.md)** | <abbr title="OWASP Juice Shop y WebGoat: apps web deliberadamente vulnerables, self-host con Docker.">Juice Shop · WebGoat</abbr> | OWASP (Docker) | SQLi, XSS, APIs (JWT/IDOR) | [Conceptos](c2-web/conceptos.md) | conceptos, mini-labs y CTFs fijados |
| C3 | <span class="coming-soon">Criptografía</span> |  |  | RSA con fallas, AES ECB, hashes |  | próximamente |
| C4 | <span class="coming-soon">Forense</span> |  |  | PCAP, memoria (Volatility), estego |  | próximamente |
| C5 | <span class="coming-soon">Reversing</span> |  |  | Ghidra, ASM x86-64, crackmes |  | próximamente |
| C6 | <span class="coming-soon">Pwn</span> |  |  | buffer overflow, ret2win, ROP |  | próximamente |
| C7 | <span class="coming-soon">Hardware</span> |  |  | firmware, UART, analizador lógico |  | próximamente |
| C8 | <span class="coming-soon">Simulacro</span> |  |  | CTF interno por equipos, 6 categorías |  | próximamente |

!!! tip "Al terminar cada táctica"
    Pregúntate si esa era la única forma de llegar a la conclusión, o solo la primera que encontraste.
    Buscar rutas alternativas suele enseñar más que la solución en sí.
