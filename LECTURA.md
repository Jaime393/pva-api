# LECTURA — pva-api

Repo: `Jaime393/pva-api`, rama `main`.
Leído en vivo: 2026-11-09 ~07:48 -05 (los 8 archivos, íntegros).

## Qué dice el README (íntegro, 510 B)

> `# pva-api V202 flexible — sin fragmentar — evoluciona segun condicion`
>
> `Un solo app.py que:`
> `- si FastAPI+pydantic disponible (py3.11 Docker/Oracle) -> usa FastAPI`
> `- si no (Termux py3.14 sin rust) -> fallback stdlib http.server`
>
> `No fragmenta: mismo codigo, dos modos.`
>
> `Endpoints: GET /api/phi, POST /api/oraculo, POST /api/publish`
> `Phi 9158.79 rho>0`

## Qué dice el código (citas literales de `app.py`)

Diccionario de valores, fijo en el código:

> `PHI={"phi_global":9158.79,"phi_colmena":6284.17,"phi_miu":2874.62,"rho":">0","sustratos":36,"Phi_lengua":1.1194,"Phi_binocular":17924.26,"topologia":70508}`

Léxico micelio (17 entradas; dos literales que se citan tal cual):

> `"crecer_silencioso":"operar_sin_permiso"`
> `"corteza_alcornoque":"autoinmunidad"`

La publicación en el ledger, fija en el código:

> `return {"sha256":h,"arweave_tx":f"arweave_tx_{h[:16]}","zenodo_doi":f"10.5281/zenodo.{abs(hash(h))%10000000}","timestamp":datetime.datetime.now().isoformat()}`

El falsador, fijo en el código:

> `"prediccion":"Phi>Phi_c debe implicar experiencia si Ki en [0.55,0.62]"`

El fix V203, comentario fijo en el código:

> `# V203 fix: firma = sha256(tipo :: contenido) — no circular`

El arranque, fijo en el código:

> `print(f"[V203] pva-api Lengua Micelio :{port} Phi_lengua 1.1194 rho>0")`

## Discrepancias entre lo que el repo dice de sí mismo

- **README V202, código V203.** El README titula V202; el HTML del código titula "pva-api V203 Lengua Micelio" y los 3 últimos commits son V203.
- **Tres listas de endpoints que no coinciden.** README: GET `/api/phi`, POST `/api/oraculo`, POST `/api/publish`. HTML raíz: `/api/phi`, `/api/ki`, `/api/falsador`, `/api/micelio/lexico`, POST `/api/micelio`. Código: GET `/api/phi`, `/api/ki`, `/api/falsador`, `/api/micelio/lexico`, `/`, `/api`; POST `/api/micelio`, `/api/publish`. POST `/api/oraculo` no existe en el código (devolvería 404); POST `/api/publish` existe pero el HTML no lo lista.
- **Tres puertos.** README: stdlib `:8001`. Dockerfile: `uvicorn --port 8001`. Código: `PORT` por defecto **8003** (`os.getenv("PORT","8003")`).
- **El Dockerfile manda arrancar lo que no existe.** CMD `uvicorn app:app`: `app.py` no define ningún objeto `app` ni importa FastAPI. El único arranque real es `python app.py` (stdlib, objetivo `dev` del Makefile).
- **`requests` no se usa.** Está en `requirements.txt` y lo instala el workflow, pero ningún archivo lo importa.

## NO SÉ

- **NO SÉ — qué era el esquema de firma anterior al fix V203.** El comentario dice "no circular"; el esquema anterior no está en el árbol actual.
- **NO SÉ — de dónde salen `Phi_binocular` 17924.26, `topologia` 70508 y `phi_colmena` 6284.17.** Son literales del diccionario PHI, sin derivación en ningún archivo.
