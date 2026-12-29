# CTF2 · OWASP WebGoat

App OWASP de **lecciones guiadas**, un paso por encima de Juice Shop. En CTF2 atacamos lo que allí
quedó ligero: **JWT** (a fondo) y **control de acceso / IDOR**. Todo sobre una **instancia real**.

## 1 · Montaje

```bash
docker run -d --name webgoat -p 8088:8080 -p 9091:9090 webgoat/webgoat
```

!!! note "Puerto"
    WebGoat usa el **8080** por defecto; si lo tienes ocupado, mapéalo a otro (aquí `8088`).

Abre **http://localhost:8088/WebGoat**, **regístrate** (usuario de ≥6 caracteres) y verás el menú
organizado por categorías OWASP: *(A1) Control de Acceso Roto*, *(A3) Inyección*, *(A7) Fallos de
Autenticación*, etc.

## 2 · IDOR: referencia directa

Lección **(A1) → Insecure Direct Object References**. Primero te autenticas en la mini-app
(`tom` / `cat`); luego abusas de la autorización.

**Paso 1 — tu propio perfil.** El botón *View Profile* hace `GET /WebGoat/IDOR/profile`. La respuesta
**cruda** trae más de lo que pinta la pantalla:

```json
{ "role": 3, "color": "yellow", "size": "small", "name": "Tom Cat", "userId": "2342384" }
```

Los dos campos que **no** se muestran son `role` y **`userId`** — ese id es la *referencia directa*.

**Paso 2 — el perfil de otro.** Reutilizas la misma sesión y pides **otro id** en la URL:

```text
GET /WebGoat/IDOR/profile/2342384   → tu perfil (Tom Cat)
GET /WebGoat/IDOR/profile/2342388   → 200  "Well done, you found someone else's profile"
                                      {role=3, color=brown, size=large, name=Buffalo Bill, userId=2342388}
```

El servidor responde **200 a un perfil ajeno** → **IDOR** confirmado (lección completada).

<figure>
  <img src="../assets/wg-idor.jpg" alt="Lección IDOR de WebGoat">
</figure>

!!! tip "Lección"
    El id es **predecible** y el servidor **no comprueba propiedad**. Es el mismo fallo que la cesta
    de Juice Shop, pero aquí ves la **referencia directa** (`userId`) directamente en la URL.

## 3 · JWT: clave débil

Lección **(A7) → JWT tokens**, tarea del endpoint `/JWT/secret`. Un JWT es
`header.payload.signature`: el payload va en **base64** (cualquiera lo lee) y la seguridad depende
**solo de la firma**. Con HS256/HS512 la firma usa un **secreto**; si es débil, lo **crackeas** y
re-firmas lo que quieras.

La tarea entrega un token HS256 ("WebGoat Token Builder") con tu identidad (`username: Tom`, `Role`).
El objetivo: cambiar `username` a `WebGoat` y que el servidor lo acepte. Flujo verificado en vivo:

```text
[1] Token de la tarea (HS256), payload:
    {"iss":"WebGoat Token Builder","sub":"tom@webgoat.org","username":"Tom",
     "Role":["Manager","Project Administrator"], ... }

[2] Crackeo del secreto (recomputar HMAC-SHA256 sobre un diccionario y comparar la firma):
    secreto encontrado: business       (de diccionario; puede variar por versión)

[3] Token forjado: el mismo payload con username -> "WebGoat", re-firmado con el secreto.

[4] POST /WebGoat/JWT/secret  con  token=<forjado>
    -> {"lessonCompleted": true}   "Felicidades, has completado la tarea"
```

**En producción** no recomputas a mano: crackeas con **`hashcat`** / **`john`** + una wordlist
(rockyou), o un script HMAC de 20 líneas; re-firmas con **`jwt_tool`** o la extensión **JWT Editor**
de Burp. Es el [mini-lab de JWT](mini-labs.md). Variante sin crackear: **`alg:none`** (firma vacía),
si el servidor no fija el algoritmo.

<figure>
  <img src="../assets/wg-jwt.jpg" alt="Lección JWT tokens de WebGoat">
</figure>

!!! warning "Lección"
    Un JWT es **datos firmados, no cifrados**: el payload se lee siempre. Un **secreto débil** (o
    aceptar `alg:none`) convierte la identidad en **falsificable**: te vuelves otro usuario (o
    `admin`) sin tocar ninguna contraseña.

!!! note "Verificado en vivo"
    El secreto del token se crackea al instante y el servidor acepta el token re-firmado
    (`lessonCompleted: true`). La lección trae además otras tareas (voting con un segundo token de
    secreto `victory`, y variantes `alg:none`, `kid`, `jku`) por si quieres ir más allá.

## 4 · Mapa familia → lección

| Familia | Lección WebGoat | Técnica |
|---|---|---|
| **IDOR** | Insecure Direct Object References | cambiar el id directo en la URL |
| **JWT** | JWT tokens | crackear el secreto + re-firmar (o `alg:none`) |

WebGoat también trae **SQL Injection (advanced)** y **XSS** si quieres reforzar lo de CTF1 a mayor
dificultad.

## 5 · Limpieza

```bash
docker rm -f webgoat
```

---

**Siguiente:** [CTF3 · picoCTF (tarea)](index.md) — o vuelve a [C2 · Web](index.md).
