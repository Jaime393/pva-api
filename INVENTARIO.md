# INVENTARIO — pva-api

Repo: `Jaime393/pva-api`, rama `main`.
Leído en vivo: 2026-11-09 ~07:48 -05 (los 8 archivos, íntegros; `.github/workflows/pva.yml` incluido).
Total: 9 entradas (8 archivos + 1 directorio), **7.268 B** en archivos. 6 commits, todos el 2026-09-10.

| Archivo | Tamaño | Qué es |
|---|---|---|
| `app.py` | 5.970 B | El único código. Servidor HTTP stdlib con 4 GET y 2 POST. |
| `README.md` | 510 B | Descripción V202 (el código ya es V203). |
| `Dockerfile` | 233 B | Imagen `python:3.11-slim`; instala requests + fastapi/uvicorn/pydantic fijados; CMD `uvicorn app:app --port 8001`. |
| `.github/workflows/pva.yml` | 190 B | Workflow on push: instala requests y compila `app.py`. |
| `requirements.txt` | 178 B | `requests` + fastapi/uvicorn opcionales (comentados). |
| `Makefile` | 141 B | Objetivos `repro`, `reproduce`, `dev`. |
| `.gitignore` | 36 B | Ignora `*.tar.gz`, `ledger_*.json`, `__pycache__/`. |
| `.env` | 10 B | Una línea clave=valor. El valor **no se reproduce** por regla. |

## Ausencias (verificado: no existen en el repo)

- Sin `LICENSE`.
- Sin `tests/` ni ningún archivo de pruebas.
- Sin datos (sin CSV, sin JSON de datos, sin papel).
- Sin logs ni resultados de ejecución.
- Sin archivos `.lean`, sin `lakefile.lean`.
- Sin `paper.pdf` ni ningún documento.

## NO SÉ

- **NO SÉ — qué variable configura `.env`.** Son 10 B, una línea clave=valor; el valor no se reproduce por regla. `app.py` solo lee `PORT` del entorno (por defecto 8003); el README afirma `:8001`. Si `.env` fija el puerto es una conexión no verificada, no un hecho.
- **NO SÉ — si la imagen Docker se construyó o corrió alguna vez.** No hay logs ni artefactos en el repo.
- **NO SÉ — si el servidor corrió alguna vez con éxito.** No hay logs en el repo; el log `micelio_log.jsonl` que el código escribiría vive fuera del repo.
- **NO SÉ — si hubo pushes a otras ramas.** Solo se leyó `main`.
