# Blue Team Homelab

Repositorio práctico de laboratorios de ciberseguridad defensiva (SOC / Blue Team), análisis de logs, despliegue de SIEM y *hardening* en Linux.

## Laboratorios

| Lab | Tema | Tecnologías / Evidencia |
| :--- | :--- | :--- |
| [`01-ssh-triage`](./01-ssh-triage/) | Detección y mitigación de fuerza bruta SSH | `auth.log`, `journalctl`, `grep`/`awk`, *hardening* |
| [`02-wazuh-siem`](./02-wazuh-siem/) | Despliegue de Wazuh SIEM *single-node* | Docker Compose, Wazuh `v4.9.0`, reglas `5503`/`5557`, MITRE `T1110.001` |

## Entorno base
- **OS:** Ubuntu 26.04.1 LTS
- **Contenedores:** Docker & Docker Compose
- **Nota de seguridad:** No se incluyen contraseñas, tokens, certificados ni archivos `.env` en este repositorio.
