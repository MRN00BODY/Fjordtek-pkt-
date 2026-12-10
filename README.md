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

### 7.2 Utstyr og koblinger

**Utstyr:**

| Enhet | Modell | Plassering | Rolle |
|---|---|---|---|
| R1 | Cisco 2911 + HWIC-2T | Hovedkontor | Gateway for Administrasjon, Support og Servere. DHCP for Administrasjon og Support. Telnet for fjernstyring (labøvelse). |
| R2 | Cisco 2911 + HWIC-2T | Salgskontor | Gateway og DHCP for Salg |
| SW1-ADM | Cisco 2960 | Hovedkontor | Switch for Administrasjon |
| SW2-SUP | Cisco 2960 | Hovedkontor | Switch for Support |
| SW3-SRV | Cisco 2960 | Hovedkontor | Switch for servernettet |
| SW4-SALG | Cisco 2960 | Salgskontor | Switch for Salg |
| ADM-PC1, ADM-PC2 | PC | Administrasjon | Klienter (DHCP) |
| SUP-PC1, SUP-PC2 | PC | Support | Klienter (DHCP) |
| SALG-PC1, SALG-PC2 | PC | Salg | Klienter (DHCP) |
| SERVER01 | Server | Servere | DNS og HTTP (intranett), fast IP |

**Koblinger:**

| Fra | Grensesnitt | Til | Grensesnitt | Kabel |
|---|---|---|---|---|
| R1 | G0/0 | SW1-ADM | Gi0/1 | Kobber, rett (straight-through) |
| R1 | G0/1 | SW2-SUP | Gi0/1 | Kobber, rett |
| R1 | G0/2 | SW3-SRV | Gi0/1 | Kobber, rett |
| R1 | S0/0/0 (DCE) | R2 | S0/0/0 (DTE) | Seriell, DCE-enden på R1 |
| R2 | G0/0 | SW4-SALG | Gi0/1 | Kobber, rett |
| ADM-PC1 / ADM-PC2 | Fa0 | SW1-ADM | Fa0/1 / Fa0/2 | Kobber, rett |
| SUP-PC1 / SUP-PC2 | Fa0 | SW2-SUP | Fa0/1 / Fa0/2 | Kobber, rett |
| SERVER01 | Fa0 | SW3-SRV | Fa0/1 | Kobber, rett |
| SALG-PC1 / SALG-PC2 | Fa0 | SW4-SALG | Fa0/1 / Fa0/2 | Kobber, rett |

**Hvorfor seriekabel mellom ruterne?** En Cisco 2911 har bare tre Gigabit-porter, men R1 trenger fire: tre til LAN-ene og én til R2. Derfor satte jeg inn en seriemodul (HWIC-2T) i begge ruterne. Modulen må settes inn mens ruteren er slått av. Seriekabelen er WAN-forbindelsen mellom hovedkontoret og salgskontoret.

**DCE og DTE:** Den enden som har DCE-kabelen, bestemmer hastigheten på linken med `clock rate`. Hos meg er R1 DCE-siden.

**Hvordan jeg ser at en kobling virker:** Prikkene i hver ende av kabelen blir grønne når linken er oppe. Seriekabelen er alltid rød i Packet Tracer, så der er det prikkene som viser om linken virker.

### 7.3 Adresseplan

| Nett | Nettadresse | Maske | Gateway | DHCP deler ut | Faste adresser |
|---|---|---|---|---|---|
| Administrasjon | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 (R1 G0/0) | .11–.254 | .1–.10 holdt av |
| Support | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 (R1 G0/1) | .11–.254 | .1–.10 holdt av |
| Servere | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 (R1 G0/2) | Ingen DHCP | SERVER01 = 192.168.30.10 |
| Salg | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 (R2 G0/0) | .11–.254 | .1–.10 holdt av |
| R1–R2 (WAN) | 10.0.0.0/30 | 255.255.255.252 | – | – | R1 = 10.0.0.1, R2 = 10.0.0.2 |

**Tanken bak adresseplanen:**

- Det tredje tallet viser avdelingen: 10 = Administrasjon, 20 = Support, 30 = Servere og 40 = Salg. Det gjør feilsøking lettere, for en adresse som begynner på 192.168.40 er alltid Salg.
- Gatewayen er alltid .1 i hvert nett.
- .1–.10 deles ikke ut av DHCP i noen av klientnettene. Da er det plass til gatewayen og andre faste ting, for eksempel skrivere.
- WAN-nettet 10.0.0.0/30 har fire adresser:
  - 10.0.0.0 er nettadressen.
  - 10.0.0.1 er R1.
  - 10.0.0.2 er R2.
  - 10.0.0.3 er kringkastingsadressen.

  Da blir det akkurat to adresser til ruterne, som er det jeg trenger.

**De tre viktigste innstillingene på en PC:**

- **IP-adressen** er adressen til maskinen i nettet.
- **Subnettmasken** viser hvilken del av adressen som er nettet. Med /24 (255.255.255.0) er de tre første tallene nettet.
- **Gatewayen** er ruteren maskinen sender trafikk til når målet er i et *annet* nett.

**Adressene klientene fikk fra DHCP:**

| Klient | IP-adresse | Gateway | DNS-server |
|---|---|---|---|
| ADM-PC1 | 192.168.10.12 | 192.168.10.1 | 192.168.30.10 |
| ADM-PC2 | 192.168.10.11 | 192.168.10.1 | 192.168.30.10 |
| SUP-PC1 | 192.168.20.11 | 192.168.20.1 | 192.168.30.10 |
| SUP-PC2 | 192.168.20.12 | 192.168.20.1 | 192.168.30.10 |
| SALG-PC1 | 192.168.40.11 | 192.168.40.1 | 192.168.30.10 |
| SALG-PC2 | 192.168.40.12 | 192.168.40.1 | 192.168.30.10 |

Tabellen viser adressene PC-ene har nå. Da jeg bygde nettet i steg 1, fikk ADM-PC1 192.168.10.11 og ADM-PC2 192.168.10.12, og testene i 7.5 er gjort med de adressene. Etter at jeg åpnet filen på nytt, byttet de to PC-ene adresse (se [kapittel 8](#8-simulation-mode)). Det er helt normalt med DHCP: en klient får en ledig adresse fra poolen, ikke alltid den samme.

### 7.4 Byggerekkefølge

Jeg bygde og testet **ett LAN om gangen**. Når testen virket, gikk jeg videre. Hvis noe ikke virket, visste jeg at feilen var i det siste jeg hadde lagt til.

| Steg | Hva jeg bygde | Hvordan jeg viste at det virket |
|---|---|---|
| 1 | LAN Administrasjon: R1 G0/0 og DHCP-poolen ADMINISTRASJON | PC-ene fikk .10.11 og .10.12, og ping til gatewayen virket (TTL=255) |
| 2 | LAN Support: R1 G0/1 og DHCP-poolen SUPPORT | Ping til Administrasjon med TTL=127 (én ruter) |
| 3 | Servernett: R1 G0/2 og SERVER01 med fast IP | Ping fra ADM-PC1 til 192.168.30.10 med TTL=127 |
| 4 | Salgskontoret: R2, G0/0 og DHCP-poolen SALG | Salg virket internt, men nådde ikke hovedkontoret ennå (ingen rute) |
| 5 | WAN-link 10.0.0.0/30 og statiske ruter | Ping Admin → Salg med TTL=126, og tracert med tre hopp |
| 6 | DNS og HTTP på SERVER01 | `nslookup`, ping med navn og nettleser med `intranett.fjordtek.local` fra Admin og Salg |

### 7.5 Slik bygde jeg nettet: steg 1–6

#### Steg 1 – LAN Administrasjon

- **Hva jeg gjorde:**
  - Plasserte R1, SW1-ADM, ADM-PC1 og ADM-PC2, og koblet dem sammen.
  - Satte inn HWIC-2T i R1 mens strømmen var av.
  - På R1 satte jeg `hostname R1` og `no ip domain-lookup`.
  - Ga G0/0 adressen 192.168.10.1/24 og slo den på med `no shutdown`.
  - Holdt av .1–.10 og laget DHCP-poolen ADMINISTRASJON.
  - Satte PC-ene på DHCP.
- **Test:** PC-ene får adresse fra DHCP og svarer på `ping 192.168.10.1`.
- **Resultat:** ✅
  - ADM-PC1 fikk 192.168.10.11, og ADM-PC2 fikk 192.168.10.12.
  - Fra ADM-PC2 ga `ping 192.168.10.1` 4/4 med TTL=255.
  - Fra ADM-PC2 ga `ping 192.168.10.11` 4/4 med TTL=128.
- **Hva jeg lærte:**
  - Porter på en ruter er av til jeg skriver `no shutdown`.
  - Prompten viser hvor jeg er: `R1(config-if)#` betyr at jeg er inne i en port.
  - TTL=255 betyr at det er en Cisco-ruter som svarer, og TTL=128 at det er en Windows-PC.

#### Steg 2 – LAN Support

- **Hva jeg gjorde:** La til SW2-SUP, SUP-PC1 og SUP-PC2 på R1 G0/1 (192.168.20.1/24), holdt av .1–.10 og laget DHCP-poolen SUPPORT.
- **Test:** PC-ene får adresse og svarer på `ping 192.168.20.1`. Ekstra: ping til Administrasjon.
- **Resultat:** ✅
  - SUP-PC1 fikk 192.168.20.11, og SUP-PC2 fikk 192.168.20.12.
  - Fra SUP-PC2 ga `ping 192.168.20.1` 4/4 (TTL=255), og `ping 192.168.20.11` ga 4/4 (TTL=128).
  - `ping 192.168.10.11` (ADM-PC1) ga 3/4 med **TTL=127**. Den første pakken fikk timeout mens ARP ble løst.
- **Hva jeg lærte:**
  - TTL=127 betyr at pakken gikk gjennom én ruter (128 − 1).
  - R1 ruter mellom nettene uten at jeg må legge inn ruter, fordi en ruter kjenner nettene som er koblet direkte til den.
  - Med `show running-config` kunne jeg sjekke at bare poolen SUPPORT fantes, og ingen ekstra pooler jeg var redd jeg hadde laget ved et uhell.

#### Steg 3 – Servernett

- **Hva jeg gjorde:**
  - Koblet SW3-SRV og SERVER01 til R1 G0/2 (192.168.30.1/24).
  - Ga SERVER01 fast IP 192.168.30.10/24, gateway 192.168.30.1 og DNS 192.168.30.10.
  - Slo av DHCP-tjenesten på serveren.
- **Test:** `ping 192.168.30.1` fra SERVER01, og `ping 192.168.30.10` fra ADM-PC1.
- **Resultat:** ✅
  - Fra SERVER01 ga `ping 192.168.30.1` først 3/4 (ARP) og så 4/4 med TTL=255.
  - Fra ADM-PC1 ga `ping 192.168.30.10` 4/4 med TTL=127.
- **Hva jeg lærte:**
  - Gatewayen (.1) og serveren (.10) er to forskjellige maskiner. For å teste serveren må jeg pinge .10, ikke .1.
  - Servere skal ha fast IP, så alle alltid finner dem på samme adresse.

Etter steg 3 kunne Administrasjon, Support og Servere snakke sammen, fordi alle tre nettene er koblet rett til R1.

#### Steg 4 – Salgskontoret (R2)

- **Hva jeg gjorde:**
  - Plasserte R2, SW4-SALG, SALG-PC1 og SALG-PC2.
  - Satte inn HWIC-2T i R2 mens strømmen var av.
  - Ga R2 `hostname R2` og `no ip domain-lookup`.
  - Ga G0/0 adressen 192.168.40.1/24, holdt av .1–.10 og laget DHCP-poolen SALG.
- **Test:** PC-ene får adresse og svarer på `ping 192.168.40.1`. Kontrolltest: ping til hovedkontoret.
- **Resultat:** ✅
  - SALG-PC1 fikk 192.168.40.11, og SALG-PC2 fikk 192.168.40.12.
  - Fra SALG-PC2 ga `ping 192.168.40.1` 4/4, og `ping 192.168.40.11` ga 4/4 (TTL=128).
  - `ping 192.168.10.11` ga **«Destination host unreachable»** fra 192.168.40.1. Det var det jeg ventet.
- **Hva jeg lærte:**
  - Hver ruter har sin egen DHCP.
  - «Destination host unreachable» fra 192.168.40.1 betyr at R2 selv svarer: «Jeg har ingen vei til 192.168.10.0.»
  - R2 kjenner bare nettene som er koblet til den, og hovedkontoret ligger bak R1. R2 trengte altså en rute.
  - En test som feiler, kan være riktig: den viste nøyaktig hva som manglet.

#### Steg 5 – WAN-link og statiske ruter

- **Hva jeg gjorde:**
  - Koblet R1 S0/0/0 og R2 S0/0/0 med en seriekabel, med DCE-enden på R1.
  - R1 fikk 10.0.0.1/30 og `clock rate 64000`, og R2 fikk 10.0.0.2/30.
  - La inn statiske ruter (se [7.8](#78-statisk-routing)): én på R1 til Salg, og tre på R2 til nettene på hovedkontoret.
- **Test:** `ping` og `tracert` fra ADM-PC1 til SALG-PC1, og `show ip route static` på R2.
- **Resultat:** ✅
  - Da jeg skrev `no shutdown` på R2, kom meldingen «Serial0/0/0, changed state to up», og prikkene på seriekabelen ble grønne.
  - `show ip route static` på R2 viste tre S-ruter (.10, .20 og .30 via 10.0.0.1).
  - ADM-PC1 → SALG-PC1 ga 4/4 med **TTL=126**, og `tracert` viste **tre hopp**: 192.168.10.1 → 10.0.0.2 → 192.168.40.11.
  - Tidene var ca. 16–22 ms, mot under 1 ms i et LAN, fordi seriell-linken på 64 kbit/s er treg.
  - Ping til 192.168.30.1 og 192.168.30.10 virket fortsatt.
- **Hva jeg lærte:**
  - /30 gir akkurat to brukbare adresser, nok til en link mellom to rutere.
  - `clock rate` skal bare stå på DCE-siden.
  - En statisk rute forteller ruteren veien til et nett den ikke er koblet til selv, og rutene må gå begge veier.
  - TTL=126 betyr to rutere på veien.

#### Steg 6 – DNS og intranett

- **Hva jeg gjorde:** Satte opp DNS og HTTP på SERVER01 (se [7.9](#79-server01-dns-og-http)):
  - A-posten `intranett.fjordtek.local` → 192.168.30.10
  - DNS Service på On
  - HTTP og HTTPS på On
  - overskriften «FjordTek Intranett» i `index.html`
- **Test:** `nslookup` og `ping` med navn, og nettleseren med `http://intranett.fjordtek.local` fra Administrasjon og Salg.
- **Resultat:** ✅
  - Fra ADM-PC1 ga `nslookup intranett.fjordtek.local` 192.168.30.10.
  - `ping intranett.fjordtek.local` ga 4/4 med TTL=127.
  - Nettleseren viste «FjordTek Intranett» både på ADM-PC1 og på SALG-PC1.
- **Hva jeg lærte:**
  - DNS gjør navn om til IP-adresser.
  - PC-ene visste hvor DNS-serveren var, fordi DHCP-poolene ga dem `dns-server 192.168.30.10`.
  - En tjeneste må være slått på for å virke.
  - Nettsiden på SALG-PC1 viser at alt virker sammen:
    - DHCP ga adressene.
    - DNS fant serveren.
    - Statisk routing fant veien over WAN.
    - HTTP leverte siden.

### 7.6 Konfigurasjon av ruterne

Jeg skrev alle kommandoene selv i CLI-fanen på ruterne og lagret med `write memory` etter hvert steg. Switchene trengte bare navn. De fungerer fra start uten noe oppsett.

Dette er konfigurasjonen på ruterne i filen. Passordene er byttet ut med `<LABPASSORD>`:

```text
! ===== R1 – hovedkontoret =====
hostname R1
enable secret <LABPASSORD>
no ip domain-lookup
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/2
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface Serial0/0/0
 ip address 10.0.0.1 255.255.255.252
 clock rate 64000
 no shutdown
!
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool ADMINISTRASJON
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.30.10
ip dhcp pool SUPPORT
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.30.10
!
ip route 192.168.40.0 255.255.255.0 10.0.0.2
!
line vty 0 4
 password <LABPASSORD>
 login
 transport input telnet
```

```text
! ===== R2 – salgskontoret =====
hostname R2
no ip domain-lookup
!
interface GigabitEthernet0/0
 ip address 192.168.40.1 255.255.255.0
 no shutdown
interface Serial0/0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
!
ip dhcp excluded-address 192.168.40.1 192.168.40.10
ip dhcp pool SALG
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
 dns-server 192.168.30.10
!
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1
ip route 192.168.30.0 255.255.255.0 10.0.0.1
```

| Kommando | Hva den gjør |
|---|---|
| `enable` → `configure terminal` | Går fra brukermodus (`R1>`) til administratormodus (`R1#`) og så til konfigurasjonsmodus (`R1(config)#`) |
| `hostname R1` | Gir ruteren et navn, så jeg ser i prompten hvilken ruter jeg jobber på |
| `no ip domain-lookup` | Hindrer at ruteren prøver å slå opp feilskrevne kommandoer som navn i DNS. Det ville låst CLI-en i flere sekunder. |
| `interface GigabitEthernet0/0` (kort: `int g0/0`) | Velger porten. Prompten blir `R1(config-if)#`. Navnet skrives i ett ord. |
| `ip address … ` + `no shutdown` | Gir porten en adresse og slår den på. Porter på en ruter er av fra start. |
| `clock rate 64000` | Bestemmer hastigheten på seriell-linken. Brukes bare på DCE-siden (R1). |
| `ip dhcp excluded-address 192.168.10.1 192.168.10.10` | Holder av .1–.10. Kommandoen tar **første og siste adresse**, ikke en maske. |
| `ip dhcp pool ADMINISTRASJON` | Lager poolen. Prompten blir `R1(dhcp-config)#`. |
| `network`, `default-router`, `dns-server` | Hvilket nett som deles ut, hvilken gateway og hvilken DNS-server klientene får |
| `ip route <nett> <maske> <neste hopp>` | Statisk rute: veien til et nett ruteren ikke er koblet direkte til |
| `write memory` | Lagrer konfigurasjonen, så den ikke forsvinner ved omstart |

**Grensesnittene på ruterne:**

| Ruter | Grensesnitt | IP-adresse | Koblet til | Status |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1/24 | SW1-ADM Gi0/1 | up / up |
| R1 | G0/1 | 192.168.20.1/24 | SW2-SUP Gi0/1 | up / up |
| R1 | G0/2 | 192.168.30.1/24 | SW3-SRV Gi0/1 | up / up |
| R1 | S0/0/0 (DCE) | 10.0.0.1/30 | R2 S0/0/0 | up / up |
| R2 | G0/0 | 192.168.40.1/24 | SW4-SALG Gi0/1 | up / up |
| R2 | S0/0/0 (DTE) | 10.0.0.2/30 | R1 S0/0/0 | up / up |

Alle koblingene har grønne prikker, og ping gjennom hver port virker (se steg 1–5). Portene jeg ikke bruker (for eksempel G0/1 og G0/2 på R2), er av.

### 7.7 DHCP

| Pool | Ruter | Nett | Gateway (`default-router`) | DNS-server | Holdt av | Deles ut |
|---|---|---|---|---|---|---|
| ADMINISTRASJON | R1 | 192.168.10.0/24 | 192.168.10.1 | 192.168.30.10 | .1–.10 | .11–.254 |
| SUPPORT | R1 | 192.168.20.0/24 | 192.168.20.1 | 192.168.30.10 | .1–.10 | .11–.254 |
| SALG | R2 | 192.168.40.0/24 | 192.168.40.1 | 192.168.30.10 | .1–.10 | .11–.254 |

Servernettet har ingen DHCP-pool, fordi serveren har fast IP.

```mermaid
sequenceDiagram
    participant PC as Klient uten IP-adresse
    participant R as Ruter (DHCP-server)
    PC->>R: DHCP Discover (kringkasting) – finnes det en DHCP-server her?
    R-->>PC: DHCP Offer – tilbud om IP-adresse, maske, gateway og DNS-server
    PC->>R: DHCP Request – jeg vil ha denne adressen
    R-->>PC: DHCP Ack – bekreftet, adressen er din i leieperioden
```

**Hvorfor trenger jeg ikke DHCP-relay?** Når klienten starter, har den ingen adresse og vet ikke hvor DHCP-serveren er. Derfor roper den ut til alle i nettet (*Discover* som kringkasting). Rutere sender ikke slike rop videre til andre nett. DHCP-serveren må derfor enten stå i samme LAN som klienten, eller så må ruteren sende forespørselen videre (DHCP-relay med `ip helper-address`). Hos meg er ruterne selv DHCP-servere, og de står i hvert klientnett. Derfor trengs ikke relay.

**Hver ruter har sin egen DHCP.** R1 deler ut adresser på hovedkontoret, og R2 på salgskontoret. Alle poolene gir likevel samme DNS-server (192.168.30.10). Det er derfor PC-ene finner intranettet i [7.9](#79-server01-dns-og-http).

### 7.8 Statisk routing

En ruter vet automatisk om nettene den er koblet direkte til. De står som C i rutetabellen. Nett som ligger bak en annen ruter, må den få beskjed om. Det kan gjøres med statiske ruter, som jeg brukte, eller med en rutingprotokoll som OSPF.


### 7.9 SERVER01: DNS og HTTP

SERVER01 har to jobber i bedriftsnettverket:

- **DNS-server:** gjør om navnet `intranett.fjordtek.local` til IP-adressen 192.168.30.10.
- **Webserver (HTTP):** viser intranettsiden til FjordTek.

**Slik satte jeg det opp:**

1. Under **Desktop → IP Configuration** ga jeg serveren fast IP:
   - IP-adresse 192.168.30.10
   - maske 255.255.255.0
   - gateway 192.168.30.1
   - DNS-server 192.168.30.10, altså seg selv
2. Under **Services → DNS** la jeg inn en A-post (*A Record*) med navnet `intranett.fjordtek.local` og adressen `192.168.30.10`. Så trykket jeg **Add** og satte **DNS Service** på **On**.
3. Under **Services → HTTP** sjekket jeg at HTTP og HTTPS sto på **On**.
4. Under **Services → HTTP → index.html → edit** byttet jeg overskriften «Cisco Packet Tracer» med **«FjordTek Intranett»** på linje 2, og trykket **Save**:

   ```html
   <center><font size='+2' color='blue'>FjordTek Intranett </font></center>
   ```

5. Under **Services → DHCP** lot jeg tjenesten stå på **Off**, fordi ruterne deler ut adressene.

| Innstilling på SERVER01 | Verdi |
|---|---|
| IP-adresse | 192.168.30.10 |
| Subnettmaske | 255.255.255.0 |
| Gateway | 192.168.30.1 |
| DNS-server | 192.168.30.10 (seg selv) |
| DNS | På, med A-posten under |
| HTTP / HTTPS | På. `index.html` viser «FjordTek Intranett». |
| DHCP | Av, fordi servernettet bare har faste adresser |

| DNS-navn | Type | Adresse |
|---|---|---|
| `intranett.fjordtek.local` | A-post | 192.168.30.10 |

**Hva er en A-post?** En oppføring i DNS som kobler et navn til en IPv4-adresse, litt som en kontakt i telefonboka. DNS er «telefonboka» i nettet: folk husker navn, mens maskinene bruker IP-adresser.

**Hvorfor fast IP på serveren?** Klientene finner tjenestene på 192.168.30.10, og DNS-posten peker dit. Hvis serveren fikk en ny adresse fra DHCP, ville både DNS-posten og intranettet slutte å virke. Klientene derimot blir flyttet, byttet ut og blir flere, og med DHCP får de riktige innstillinger automatisk.

**Hvorfor må serveren ha gateway?** Serveren svarer klienter i andre nett (Administrasjon, Support og Salg). Svarene må sendes til gatewayen 192.168.30.1. Uten gateway kunne serveren bare svart maskiner i sitt eget nett.

## 7.10 Porter og tjenesteflyt

IP-adressen finner riktig **maskin**. Porten finner riktig **tjeneste** på maskinen. En server kan ha mange tjenester samtidig, og hver tjeneste lytter på sitt eget portnummer.

| Tjeneste | Protokoll og port | Hvor | Brukes til |
|---|---|---|---|
| DNS | UDP 53 | SERVER01 | Gjøre `intranett.fjordtek.local` om til 192.168.30.10 |
| HTTP | TCP 80 | SERVER01 | Intranettsiden |
| HTTPS | TCP 443 | SERVER01 | Kryptert nettside (slått på, men ikke brukt i testene) |
| DHCP | UDP 67 / 68 | R1 og R2 | Dele ut IP-adresse, gateway og DNS-server |
| Telnet | TCP 23 | R1 | Fjernstyring, ukryptert (labøvelse i [7.11](#711-telnet-på-r1-fjernadministrasjon-som-labøvelse)) |
| SSH | TCP 22 | – | Fjernstyring, kryptert (ikke satt opp, videre arbeid) |
| ICMP | (ingen port) | Alle | `ping` og `tracert` |

**TCP eller UDP?**
- **TCP** setter opp en forbindelse først (treveis håndtrykk) og sjekker at alt kommer fram. Det brukes når alt må komme riktig fram, for eksempel en nettside.
- **UDP** sender bare pakken, uten forbindelse. Det er raskere og brukes til korte spørsmål og svar, som DNS.

**Hvorfor bør bare nødvendige porter være åpne?** Hver åpen port er en mulig vei inn til maskinen. Derfor ville jeg brukt SSH i stedet for Telnet, og ACL, i et ekte nettverk.

### 7.11 Telnet på R1: fjernadministrasjon som labøvelse

Telnet viser at fjernstyring av en ruter også er en tjeneste i nettverket, og at den lytter på en port (TCP 23).

**Før:** Med `show running-config` så jeg at R1 ikke hadde `enable secret`, og at det bare sto `login` under `line vty 0 4`, uten passord. Da kan ingen logge inn med Telnet.

**Dette skrev jeg på R1.** Passordene skrev jeg bare inn i Packet Tracer, aldri her:

```text
configure terminal
enable secret <LABPASSORD>
line vty 0 4
 password <LABPASSORD>
 login
 transport input telnet
end
write memory
```

`write memory` ga `[OK]`, og konfigurasjonen er lagret.

- `line vty 0 4` velger de virtuelle linjene som brukes når noen kobler seg til over nettverket. Det er fem linjer, så fem kan være koblet til samtidig.
- `password` og `login` gjør at man må skrive passord for å komme inn.
- `transport input telnet` gjør at Telnet er lov på linjene.
- `enable secret` beskytter administratormodusen (`R1#`). Passordet lagres som en hash.

**Test fra ADM-PC1 (Desktop → Command Prompt):**
1. `telnet 192.168.10.1`, og så vty-passordet. Prompten ble `R1>`.
2. `enable`, og så enable-passordet. Prompten ble `R1#`.
3. `show ip interface brief`
4. Logg ut med `exit`.

Passordene vises ikke på skjermen mens man skriver dem.

**Resultat:** ✅ Jeg kom inn på R1 fra ADM-PC1 og fikk `R1#`. Begge passordene virket. `show ip interface brief` over Telnet viste:

```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.10.1    YES manual up                    up
GigabitEthernet0/1     192.168.20.1    YES manual up                    up
GigabitEthernet0/2     192.168.30.1    YES manual up                    up
Serial0/0/0            10.0.0.1        YES manual up                    up
Serial0/0/1            unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

**Hva viser testen?** Jeg styrte R1 fra en PC over nettverket, uten konsollkabel. Jeg måtte gjennom to passord: ett for å komme inn på vty-linjene og ett (`enable secret`) for administratormodus. Feilene jeg gjorde underveis, står i [9.2](#92-feil-jeg-gjorde-underveis).

**Om passordene i konfigurasjonen:** `enable secret` lagres alltid som en hash. vty-passordet står derimot i klartekst i `show running-config`, fordi `service password-encryption` ikke er slått på. Den kommandoen ville gjort det litt vanskeligere å lese passordet, men den beste løsningen er SSH.

**Hvorfor Telnet ikke er bra i dag:** Telnet sender alt som vanlig tekst, også passordet. Hvem som helst som fanger trafikken, kan lese det. **SSH** (TCP-port 22) krypterer alt, og det er det man bruker i dag. I et ekte nettverk ville jeg bare tillatt SSH (`transport input ssh`) og latt bare administrasjonsnettet få koble til, med en ACL.

### 7.12 Tester i Packet Tracer

| ID | Hva testes | Kommando / handling | Forventet resultat | Faktisk resultat |
|---|---|---|---|---|
| T-P1 | Koblinger og porter | Grønne prikker og meldinger i CLI | Alle brukte porter er oppe | ✅ Alle kablene har grønne prikker. S0/0/0 meldte «changed state to up» da begge ender var slått på. |
| T-P2 | Hvert LAN mot egen gateway | `ping` til gatewayen fra én maskin i hvert nett | Svar fra .1 i hvert nett | ✅ Disse fikk svar med TTL=255 (se steg 1–4): ADM-PC2 → .10.1, SUP-PC2 → .20.1, SERVER01 → .30.1 og SALG-PC2 → .40.1. |
| T-P3 | Routing på hovedkontoret | `ping` mellom nettene bak R1 | Svar med TTL=127 (én ruter) | ✅ SUP-PC2 → ADM-PC1: TTL=127. ADM-PC1 → SERVER01: 4/4 med TTL=127. |
| T-P4 | Rutetabell | `show ip route static` på R2 | Tre S-ruter via 10.0.0.1 | ✅ S 192.168.10.0/24, S 192.168.20.0/24 og S 192.168.30.0/24 via 10.0.0.1 |
| T-P5 | Routing mellom kontorene | `ping 192.168.40.11` fra ADM-PC1 | Svar med TTL=126 (to rutere) | ✅ 4/4 med TTL=126, 16–22 ms |
| T-P6 | Nettverksvei | `tracert 192.168.40.11` fra ADM-PC1 | 3 hopp: 192.168.10.1 → 10.0.0.2 → SALG-PC1 | ✅ 3 hopp: 192.168.10.1 → 10.0.0.2 → 192.168.40.11 |
| T-P7 | DHCP | IP Configuration på PC-ene | Adresse i riktig nett, riktig gateway og DNS-server 192.168.30.10 | ✅ Alle seks PC-ene fikk .11 og .12 i sitt nett, med riktig gateway (se [7.3](#73-adresseplan)). |
| T-P8 | DNS og HTTP med navn | `nslookup` og `ping` med navn, og nettleser med `http://intranett.fjordtek.local` | Navnet gir 192.168.30.10, og intranettsiden vises | ✅ Fra ADM-PC1: `nslookup` ga 192.168.30.10, og ping med navn ga 4/4 (TTL=127). Nettleseren viste «FjordTek Intranett» på ADM-PC1 og SALG-PC1. |
| T-P9 | Telnet | `telnet 192.168.10.1` fra ADM-PC1 | Passord spørres, og jeg kommer inn på R1 | ✅ Kom inn med vty-passordet (`R1>`) og enable-passordet (`R1#`). `show ip interface brief` virket over Telnet (se [7.11](#711-telnet-på-r1-fjernadministrasjon-som-labøvelse)). |

