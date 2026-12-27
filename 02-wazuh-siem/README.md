# Lab 02 — Wazuh SIEM (Single-Node Docker)

## Entorno y arquitectura
- **Host:** Ubuntu 26.04.1 LTS (`OCTAMONSTER2`)
- **Stack:** Wazuh `v4.9.0` single-node (`indexer`, `manager`, `dashboard`) en Docker Compose.
- **Agente:** `octamonster2-ubuntu` (ID `001`, estado `active`).
- **Validación de infraestructura:** `vm.max_map_count` verificado, clúster de indexer en estado `GREEN`.

## Evidencia de detección (Threat Hunting)
Se provocaron intentos fallidos de autenticación en el host (`sudo su`) y se verificó la indexación en tiempo real en el dashboard de Wazuh (64 alertas totales, `Authentication failure: 2`, `Authentication success: 2`):
- **Regla `5503` (Nivel `5`):** `PAM: User login failed.` — MITRE `T1110.001` (*Credential Access*).
- **Regla `5557` (Nivel `5`):** `unix_chkpwd: Password check failed.` — MITRE `T1110.001` (*Credential Access*).
- **Regla `52002` (Nivel `3`):** `Apparmor DENIED`.
- **Regla `5501` (Nivel `3`):** `PAM: Login session opened.` — MITRE `T1078`.
- **Regla `510` (Nivel `7`):** `Host-based anomaly detection event (rootcheck)`.

## Notas operativas
- No se incluyen `docker-compose.yml`, certificados ni credenciales en este repositorio.
