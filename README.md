# Fjordtek-pkt-

### Innhold

- [7. Packet Tracer-topologi og routing](#7-packet-tracer-topologi-og-routing)
- [8. Simulation Mode](#8-simulation-mode)
- [9. Feilsøking](#9-feilsøking)
- [10. Akseptansetest](#10-akseptansetest)
- [11. Oppsummering](#11-oppsummering)
- [Kilder og hjelpemidler](#kilder-og-hjelpemidler)

---

## 7. Packet Tracer-topologi og routing

Dette kapittelet viser hvordan bedriftsnettverket er bygget: topologi, utstyr, adresser, konfigurasjon, routing og tjenester. I 7.5 forklarer jeg steg for steg hvordan jeg bygde det.

### 7.1 Topologi

```mermaid
flowchart TB
    subgraph HK["Hovedkontor"]
        R1["R1 · Cisco 2911<br/>G0/0 192.168.10.1<br/>G0/1 192.168.20.1<br/>G0/2 192.168.30.1"]
        SW1["SW1-ADM"]
        SW2["SW2-SUP"]
        SW3["SW3-SRV"]
        ADM["ADM-PC1 og ADM-PC2<br/>192.168.10.0/24 (DHCP)"]
        SUP["SUP-PC1 og SUP-PC2<br/>192.168.20.0/24 (DHCP)"]
        SRV["SERVER01<br/>192.168.30.10 (fast)<br/>DNS og HTTP"]
        R1 ---|"G0/0"| SW1
        R1 ---|"G0/1"| SW2
        R1 ---|"G0/2"| SW3
        SW1 --- ADM
        SW2 --- SUP
        SW3 --- SRV
    end
    subgraph SA["Salgskontor"]
        R2["R2 · Cisco 2911<br/>G0/0 192.168.40.1"]
        SW4["SW4-SALG"]
        SALG["SALG-PC1 og SALG-PC2<br/>192.168.40.0/24 (DHCP)"]
        R2 ---|"G0/0"| SW4
        SW4 --- SALG
    end
    R1 ===|"WAN 10.0.0.0/30<br/>S0/0/0 .1 ↔ S0/0/0 .2"| R2
