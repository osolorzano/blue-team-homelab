cat << 'EOF' > README.md
# 01 - Detección y mitigación de fuerza bruta SSH en Linux

## Objetivo
Identificar intentos de acceso no autorizados por fuerza bruta mediante análisis de logs (`auth.log` / `journalctl`) y aplicar controles de *hardening* para reducir la superficie de ataque.

## 1. Detección (Triage de logs)
Comando ejecutado para aislar y contar las direcciones IP con más intentos fallidos:

```bash
grep "Failed password" sample_auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr
