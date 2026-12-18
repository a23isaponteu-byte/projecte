# Infraestructura segura i mini-SOC per a una pime

**Mòdul:** ASIX-0379-PROJ  
**Autors:** Ismael Lemaghi i Isaac Ponce

## Descripció
Projecte de disseny, desplegament i assegurament d'una infraestructura tecnològica integral per a una petita i mitjana empresa (pime) del sector serveis, incorporant un mini-SOC intern (Wazuh) per a la detecció primerenca d'amenaces i la continuïtat del negoci.

## Estructura del repositori
- `docs/`: Documentació tècnica i diagrames de topologia.
- `scripts/`: Scripts d'automatització, hardening i còpies de seguretat (3-2-1).
- `ansible/`: Playbooks i inventaris per a la gestió *Infra-as-Code*.
- `configs/`: Fitxers de configuració de xarxa, tallafocs, HAProxy, Keepalived i SIEM Wazuh.
