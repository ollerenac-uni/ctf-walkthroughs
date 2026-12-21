# C2 · Web — Conceptos (30 min)

<!-- !!! abstract "Embudo"
    De la **idea madre** (arriba) a las **tres familias** concretas (abajo). Cada nivel acota más;
    al final, cada familia tiene su [mini-lab](mini-labs.md) de práctica. -->

<!-- | Nivel | Min | Qué |
|---|---|---|
| 1–3 | 0–15 | lo general: confianza, HTTP, el patrón común |
| 4–6 | 15–28 | lo específico: SQLi, XSS, APIs (JWT/IDOR) |
| 7 | 28–30 | puente a los CTFs | -->

## 1 · Modelo de confianza web

- Cliente ↔ servidor: el navegador manda **peticiones**, el servidor **responde**.
- Regla de oro: **todo lo que llega del cliente es input no confiable** — URL, formularios, headers,
  cookies. El usuario puede cambiarlo **todo**.
- Una vulnerabilidad web = **el servidor confía en algo que no debería**. De aquí cuelgan las tres
  familias de hoy.

<div style="height: 360px"></div>

## 2 · El canal: HTTP

Aquí "HTTP" significa el **protocolo de aplicación**: métodos, headers, estado,
sesión y los sitios por donde entra tu input. Ese protocolo es el mismo lo uses
sobre texto plano o sobre TLS. HTTPS no es un protocolo aparte: es el mismo HTTP
dentro de un túnel cifrado. Por eso solo la subsección 2.4 distingue HTTP de
HTTPS, que es la única sobre el transporte. Regla: si hablas de semántica, di
HTTP (vale para ambos); si hablas de cifrado, HTTP vs HTTPS.

### 2.1 · HTTP: el canal

- El navegador manda una **petición**, el servidor devuelve una **respuesta**. Una por una.
- HTTP es **sin estado** (stateless): cada petición llega sola, el servidor no recuerda la anterior.

<div style="height: 360px"></div>

### 2.2 · Anatomía y métodos

Una petición tiene **método**, ruta, **headers**, **cookies** y **cuerpo**. La
respuesta tiene código de estado, headers y cuerpo.

Métodos que verás:

- **GET** — pide un recurso; los datos van en la URL (query string).
- **POST** — envía datos; van en el cuerpo.
- **PUT / DELETE / PATCH** — crean, borran o modifican; habituales en APIs REST.
  Importan para IDOR: cambias el método y el id para tocar un recurso ajeno.

Tu input entra por cuatro sitios: **query string**, **cuerpo**, **headers** y
**cookies**. Esos son los puntos de inyección del resto de la clase.

<div style="height: 360px"></div>

??? note "Anatomía de una petición"
    ```http
    POST /login HTTP/1.1
    Host: tienda.htb
    Cookie: session=eyJ...              ← quién eres
    Content-Type: application/x-www-form-urlencoded

    username=jenny&password=1234        ← tu input (no confiable)
    ```
    Todo lo editable por ti —ruta, cookie, cuerpo— es un punto de entrada potencial.

??? note "¿Y las versiones? HTTP/1.1, /2, /3"
    Coexisten las tres. Cambian el transporte y el rendimiento: texto frente a
    binario, multiplexado, y /3 sobre QUIC/UDP. No cambian la semántica. Los
    métodos, los headers y el cuerpo son iguales, así que la superficie de ataque
    es la misma. Por eso razonamos sobre "HTTP" a secas.

### 2.3 · Estado y sesión

- HTTP no recuerda. Para saber quién eres en cada petición, el servidor te da una
  **cookie** o un **token** tras el login. Lo reenvías en cada petición.
- Es el puente a la familia **APIs**: si el token se puede falsificar (JWT) o el
  id se puede cambiar (IDOR), te vuelves otro.

Estado y sesión son de la capa de aplicación. HTTPS no añade estado, solo cifra.
La misma cookie viaja igual, solo que protegida en tránsito (flag `Secure`, ver
2.4). Por eso aquí decimos "HTTP" sin más: vale para HTTP y HTTPS.

??? note "Sesión HTTP ≠ sesión TLS"
    Existe algo llamado "sesión TLS" (session tickets o resumption): es reusar el
    handshake de cifrado para no renegociarlo cada vez. No tiene nada que ver con
    tu identidad de login. Mismo nombre, capa distinta.

### 2.4 · HTTP vs HTTPS

- `HTTPS = HTTP + TLS`. TLS es una capa entre HTTP y TCP: **cifra y autentica el
  transporte**, no la aplicación.
- TLS protege contra un tercero que escucha el cable (sniffing, MITM). No protege
  contra el **endpoint**: el atacante es un extremo de la conexión y tiene la
  clave en su navegador.
- Las tres familias funcionan igual con o sin TLS. El ataque vive en la capa de
  aplicación, encima del túnel.
- Puente a C1: HTTPS mata al sniffer pasivo que roba una contraseña del cable. No
  mata a SQLi, a XSS ni a los ataques de identidad.

<div style="height: 360px"></div>

??? note "¿Qué protege TLS y qué no?"
    - Transporte: sí. Un tercero no lee ni altera el tráfico.
    - Aplicación: no. El servidor recibe el request en claro tras descifrar; la
      vulnerabilidad sigue ahí.
    - Endpoint: no. Tú controlas tu navegador y lees tu propia cookie descifrada.
    - Relacionado con TLS pero fuera del alcance de las tres familias: el flag
      `Secure` de las cookies, HSTS, el mixed content y la validación del certificado.

### 2.5 · Herramientas

Para ver y tocar el canal:

- **DevTools (F12)** → pestañas Network y Storage.
- **`curl`** → repetir y modificar una petición desde la terminal.
- **Burp Suite** → proxy que intercepta y edita el tráfico.

Burp intercepta HTTPS instalando su propia **CA** en tu máquina: hace de
intermediario autorizado, así que ves el texto plano aunque el sitio use HTTPS.

## 3 · El patrón común

Una sola idea, tres caras. Un dato del usuario **cruza una frontera** y el otro lado lo **interpreta**
como algo con poder:

- como **consulta a la base de datos** → **SQLi**
- como **HTML / JavaScript en el navegador** → **XSS**
- como **identidad o permiso** → **APIs: JWT / IDOR**

Si entiendes esto, las tres familias son variaciones del **mismo error**: mezclar **datos** con
**código** o con **identidad**.

## 4 · SQLi

- El input entra en una **consulta SQL** sin separar datos de código.
- **Bypass de login:** `' OR 1=1 -- ` vuelve el `WHERE` siempre-verdadero.
- **UNION:** pegar un `UNION SELECT` para leer **otras tablas** (usuarios, hashes).
- **Blind:** sin ver el resultado directo; se infiere por **booleano** o por **tiempo**.
- **Señal:** una comilla `'` rompe la página o cambia el comportamiento.

## 5 · XSS

- El input se **refleja en el HTML/JS** y se ejecuta en el navegador de **otra víctima**.
- Tipos: **reflejado** (en la respuesta inmediata), **almacenado** (guardado y servido a otros),
  **DOM** (en el JavaScript del cliente).
- Impacto típico: **robar la cookie de sesión** → suplantar al usuario.
- **Señal:** tu input aparece *tal cual* en la página, sin escapar.

## 6 · APIs: JWT e IDOR

**JWT** — el token *es* tu identidad firmada:

- `header.payload.signature`, cada parte en base64url; el payload dice quién eres (`"sub":"user"`).
- Fallos: **clave débil** (crackearla y re-firmar como `admin`), **`alg:none`** (sin firma).
- **Señal:** una cookie/token con **tres partes** separadas por puntos.

**IDOR** — referencia directa sin control de acceso:

- `/api/user/123` → cambias a `124` y ves datos de otro, porque **nadie comprueba que te pertenece**.
- **Señal:** identificadores **predecibles** en la URL o el cuerpo (secuenciales, tu nombre…).

## 7 · Puente a los CTFs

- Checklist mental para cualquier web: **¿dónde entra mi input?** y **¿como qué lo interpreta el
  otro lado?** (consulta, marcado, identidad).
- CTF1 (Easy) y CTF2 (intermedio) son estas familias **encadenadas** en una app real.
- Antes de los retos, pasa por los **[mini-labs](mini-labs.md)**: una práctica corta por familia.
