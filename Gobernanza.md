# Gobernanza CIA/CIS

Cada módulo impacta un pilar de la **Tríada CIA** y se mitiga con un **Control CIS**.

## Tríada CIA

- **Confidencialidad:** keylogger, steganography, backdoor, dns_tunneling.
- **Integridad:** trojan, rootkit, fileless, supply_chain.
- **Disponibilidad:** ransomware, wiper, worm, botnet, logic_bomb, cryptominer.

## Matriz de módulos

| # | Módulo | Pilar CIA | Control CIS |
|---|---|---|---|
| 10 | [fileless](https://github.com/DDoZl/easml-framework/blob/main/modulos/fileless/README.md) | Integridad | CIS 2 — Inventario de Activos |
| 03 | [keylogger](https://github.com/DDoZl/easml-framework/blob/main/modulos/keylogger/README.md) | Confidencialidad | CIS 3 — Protección de Datos |
| 09 | [steganography](https://github.com/DDoZl/easml-framework/blob/main/modulos/steganography/README.md) | Confidencialidad | CIS 3 — Protección de Datos |
| 06 | [backdoor](https://github.com/DDoZl/easml-framework/blob/main/modulos/backdoor/README.md) | Confidencialidad | CIS 4 — Seguridad de Dispositivos |
| 05 | [trojan](https://github.com/DDoZl/easml-framework/blob/main/modulos/trojan/README.md) | Integridad | CIS 7 — Protección Email/Web |
| 11 | [logic_bomb](https://github.com/DDoZl/easml-framework/blob/main/modulos/logic_bomb/README.md) | Disponibilidad | CIS 7 — Protección Email/Web |
| 07 | [rootkit](https://github.com/DDoZl/easml-framework/blob/main/modulos/rootkit/README.md) | Integridad | CIS 8 — Auditoría de Cuentas |
| 12 | [cryptominer](https://github.com/DDoZl/easml-framework/blob/main/modulos/cryptominer/README.md) | Disponibilidad | CIS 8 — Auditoría de Cuentas |
| 02 | [wiper](https://github.com/DDoZl/easml-framework/blob/main/modulos/wiper/README.md) | Disponibilidad | CIS 10 — Copias de Seguridad |
| 01 | [ransomware](https://github.com/DDoZl/easml-framework/blob/main/modulos/ransomware/README.md) | Disponibilidad | CIS 11 — Recuperación de Datos |
| 04 | [worm](https://github.com/DDoZl/easml-framework/blob/main/modulos/worm/README.md) | Disponibilidad | CIS 13 — Monitoreo y Defensa de Red |
| 08 | [botnet](https://github.com/DDoZl/easml-framework/blob/main/modulos/botnet/README.md) | Disponibilidad | CIS 13 — Monitoreo y Defensa de Red |
| 14 | [dns_tunneling](https://github.com/DDoZl/easml-framework/blob/main/modulos/dns_tunneling/README.md) | Confidencialidad | CIS 13 — Monitoreo y Defensa de Red |
| 13 | [supply_chain](https://github.com/DDoZl/easml-framework/blob/main/modulos/supply_chain/README.md) | Integridad | CIS 15 — Seguridad de Servidores |

Fuente de verdad: `data/catalogo.json` (contrato `contracts/v1/catalogo.schema.json`).
Para agregar un módulo, sigue la [guía de nuevo módulo](Nuevo-Modulo).
