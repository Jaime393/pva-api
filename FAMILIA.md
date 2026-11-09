# FAMILIA — pva-api

Repo: `Jaime393/pva-api`, rama `main`.
Leído en vivo: 2026-11-09 ~07:48 -05.

## Familia PVA (7 repos, todos head 2026-09-10)

| Repo | Papel declarado | Versión |
|---|---|---|
| `pva-docker-template` | Plantilla Docker + Make para reproducir un paper | V202 |
| `pva-ledger` | Registro inmutable (Arweave + Zenodo DOI) | V202 |
| `pva-lean-bridge` | Puente LaTeX → Lean 4 | V202 |
| `pva-orchestrator` | Orquestador (encadena lint + docker + lean + ledger + swarm) | V202 |
| `pva-swarm` | Validación adversarial distribuida | V202 |
| `pva-lint` | Linter PVA (score 0–1) | V202 |
| **`pva-api`** | **API flexible (oráculo + swarm + ledger)** | **V203, el único** |

Los 7 comparten marca V202 (salvo este, V203), firma `rho(x)>0` y
construcción en un solo día (2026-09-10). Todos minados en la ola 4
salvo `pva-lint`, pendiente en la tanda 3 junto a este repo.

## Valores que circulan (verificado contra las minerías de la ola 4)

- `phi_global` **9158.79**: en el PHI de este repo, en el README de
  este repo y en el `pva.yml` de pva-orchestrator. Coincide.
- `phi_miu` / Φ **2874.62**: en el PHI de este repo y en los 4 repos
  v150 (`miu-v150-memoria-fractal-phi4`, `lod-c20-predictor`,
  `arte-phi4-generador`, `global-mind-gossip-phi4`). Coincide.
- Fórmula Ki con banda **[0.55, 0.62]**: en este repo (multiplicador
  0.618), en pva-lean-bridge y en pva-lint (según sus minerías y
  READMEs). Coincide la banda; el multiplicador 0.618 es la
  convención del Grimorio, distinta de la φ=1.618 de v150 y
  lean-bridge (φ^4/2=3.427). Sin reconciliar en ningún archivo.
- `ledger_publish`: la misma función está en este repo y en
  pva-ledger, con el mismo defecto medido (el "DOI" cambia por
  proceso porque usa `hash()` de Python).
- `phi: 5478.42` en `cli.py` y `pva_dashboard.json` de
  pva-orchestrator: distinto de 9158.79, sin explicar en ningún
  archivo.
- `pva-api` queda **fuera de la cadena** del orquestador: el README
  de pva-orchestrator encadena 5 repos (lint, docker, lean, ledger,
  swarm) y no incluye a `pva-api`, aunque su `phi_global` coincide
  con el de este repo.

## Relaciones declaradas (sin evidencia de consumo)

- El commit inicial dice "oraculo + swarm + ledger". El código no
  llama a ningún otro repo: no importa nada de `pva-swarm` ni de
  `pva-ledger`; reimplementa `ledger_publish` en local.
- El log de POST `/api/micelio` apunta a
  `~/miu-ecosistema/data/micelio_log.jsonl`: el único vínculo del
  código con el resto del ecosistema es una ruta de archivo en el
  checkout de `miu-ecosistema`, no una llamada.
- El Dockerfile instala `fastapi==0.95.1 uvicorn==0.22.0
  python-multipart==0.0.6 pydantic==1.10.13`, las mismas versiones
  fijadas que pva-swarm (según su minería).
- El workflow `.github/workflows/pva.yml` es el mismo patrón que los
  demás pva: on push, instalar requests, compilar. Solo compila.

## NO SÉ

- **NO SÉ — si algún otro repo o servicio consumió esta API.** No hay
  logs, ni clientes, ni referencias en los archivos leídos.
- **NO SÉ — si `pva-lint` (pendiente de minar) comparte el mismo
  `ledger_publish` o su propio cálculo.** Se verá en su minería.
