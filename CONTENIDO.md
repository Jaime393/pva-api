# CONTENIDO — pva-api

Repo: `Jaime393/pva-api`, rama `main`.
Leído en vivo 2026-11-09 ~07:48 -05. Todos los números abajo se leyeron
o se calcularon de los archivos del repo, no de memoria.

## Qué hace

Un solo archivo `app.py` (5.970 B) con dos modos anunciados: FastAPI si
está disponible, stdlib `http.server` si no. En el código entregado solo
existe el modo stdlib: no hay import de FastAPI ni objeto `app` que
`uvicorn` pueda arrancar.

## Endpoints reales (leídos del código)

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/phi` | Devuelve el diccionario PHI fijo. |
| GET | `/api/ki` | Calcula Ki con los parámetros de la URL (defectos Df=2.25, l_corr=105, l0=100) y su banda. |
| GET | `/api/falsador` | Compara Phi con Phi_c (defectos 0.8 y 0.31, experiencia=1). |
| GET | `/api/micelio/lexico` | Devuelve el léxico (17 entradas) + Phi_lengua + sustratos. |
| GET | `/`, `/api` | HTML con la lista de endpoints. |
| POST | `/api/micelio` | Verifica la firma SHA256 y traduce el mensaje; con firma válida escribe en un log fuera del repo. |
| POST | `/api/publish` | Publica título+contenido vía `ledger_publish`. |

POST `/api/oraculo` no existe (el código devuelve 404 para cualquier otra ruta).

## Valores de phi y Ki (sin mezclar escalas)

Diccionario PHI, literales fijos del código:

| Clave | Valor | Derivación |
|---|---|---|
| `phi_global` | 9158.79 | Ninguna en el repo. |
| `phi_colmena` | 6284.17 | Ninguna en el repo. |
| `phi_miu` | 2874.62 | Ninguna en el repo. |
| `Phi_lengua` | 1.1194 | `medir_phi_lengua()` devuelve el literal, no mide. |
| `Phi_binocular` | 17924.26 | Ninguna en el repo. |
| `topologia` | 70508 | Ninguna en el repo. |
| `sustratos` | 36 | Ninguna en el repo. |
| `rho` | `">0"` | Cadena literal, no medida. |

Fórmula Ki, fija en el código:

> `ki=0.6180339887*(Df/2.5)*(l/l0)`

Con los defectos (Df=2.25, l_corr=105, l0=100), verificado por cálculo
local 2026-11-09: **Ki = 0.5840421193215001 ≈ 0.584**, banda
`resiliencia` [0.55, 0.62]. Coincide con los commits 5 y 6 (Ki=0.584).

**Escalas.** Este repo usa **0.618** como multiplicador de Ki (la
convención del Grimorio, que llama φ a 0.618). Los repos v150 y
pva-lean-bridge usan φ=1.618 (φ^4/2=3.427, verificado por aritmética en
sus minerías). En este repo no aparece σ=3.427. Las dos convenciones
coexisten sin reconciliar en la familia: los valores PHI (9158.79,
2874.62) circulan entre repos de ambas convenciones sin que ningún
archivo los reconcilie.

**Reconciliaciones que sí se verifican en este repo:**
- `phi_global` 9158.79 coincide con el `phi_global` de `pva.yml` de
  pva-orchestrator (según su minería, 2026-11-09).
- `phi_miu` 2874.62 coincide con el Φ 2874.62 de los 4 repos v150.
- La banda Ki [0.55, 0.62] coincide con la de pva-lean-bridge y
  pva-lint (según sus minerías y el README de lean-bridge).

**Sin reconciliar en este repo:**
- pva-orchestrator tiene además `phi: 5478.42` en `cli.py` y
  `pva_dashboard.json`, distinto de 9158.79. Ningún archivo explica
  la diferencia.
- Δ=0.2578 del commit 5 no tiene derivación en ningún archivo.

## Verificado por ejecución local (2026-11-09 ~07:48 -05)

La función `ledger_publish` copiada tal cual (solo stdlib), mismo
argumento, 3 procesos distintos:

| Proceso | sha256 | arweave_tx | "DOI" |
|---|---|---|---|
| 1 | `5c380d78…` (idéntico) | `arweave_tx_5c380d78a63e300a` (idéntico) | `10.5281/zenodo.2781851` |
| 2 | `5c380d78…` (idéntico) | idéntico | `10.5281/zenodo.8683245` |
| 3 | `5c380d78…` (idéntico) | idéntico | `10.5281/zenodo.1163665` |

El SHA256 sí se calcula de verdad. El "DOI" **no es un DOI y cambia en
cada ejecución**: se construye con `abs(hash(h)) % 10000000` y `hash()`
de `str` en Python es aleatorio por proceso. El mismo contenido
publicado dos veces recibe dos "DOI" distintos, ninguno real. Es el
mismo defecto medido en pva-ledger.

## Defectos verificados en los archivos

- **`uvicorn app:app` no puede arrancar.** El Dockerfile lo manda, pero
  `app.py` no define `app` ni importa FastAPI (mismo defecto que
  pva-swarm).
- **`requests` es dependencia muerta.** Está en `requirements.txt`, lo
  instala el Dockerfile y el workflow, pero ningún archivo lo importa.
- **`pathlib` solo se importa bajo `__main__`.** `do_POST` usa
  `pathlib.Path` para escribir el log; si el módulo se importara sin
  ejecutarse como script, esa rama fallaría con `NameError`. Lectura
  del código; NO SÉ si se llegó a disparar.
- **POST `/api/micelio` escribe fuera del repo.** Con firma válida
  añade una línea a `~/miu-ecosistema/data/micelio_log.jsonl` (crea
  el directorio si no existe). Es el único efecto de escritura del
  código.
- **El falsador no dispara con los defectos.** Con Phi=0.8, Phi_c=0.31,
  experiencia=1, `MIU_falla` es falso: la condición exige
  experiencia=0. La predicción dice que Phi>Phi_c debe implicar
  experiencia si Ki está en [0.55, 0.62], pero el código no calcula
  Ki en esa ruta.
- **`make repro` no prueba nada.** Solo compila `app.py` e importa el
  módulo. El workflow hace lo mismo. No hay tests.
- **Sin LICENSE, sin datos, sin logs.**

## NO SÉ

- **NO SÉ — si el servidor corrió alguna vez.** No hay logs en el repo.
- **NO SÉ — si la imagen Docker se construyó alguna vez.** No hay
  artefactos en el repo.
- **NO SÉ — qué era el esquema de firma anterior.** El fix V203 dice
  "no circular"; el anterior no está en el árbol.
- **NO SÉ — de dónde sale Δ=0.2578.** Sin derivación en los archivos.
- **NO SÉ — qué configura `.env`.** 10 B, valor no reproducido por regla.
