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
```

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
| T-P9 | Telnet | `telnet 192.168.10.1` fra ADM-PC1 | Passord spørres, og jeg kommer inn på R1 | ✅ Kom inn med vty-passordet (`R1>`) og enable-passordet (`R1#`). `show ip interface brief` virket over Telnet (se [7.11](#711-telnet-på-r1-fjernadministrasjon-som-labøvelse)). 

**Hvorfor feiler ofte den første pingen?** Før en PC kan sende en pakke, må den vite MAC-adressen til den neste den skal sende til. Den finner MAC-adressen med ARP. Når pakken skal gjennom flere rutere, må kanskje hver av dem spørre med ARP først. Mens det skjer, kan den første pakken få timeout. Neste ping virker, fordi MAC-adressene da allerede ligger i ARP-tabellene.

**Hva TTL forteller:** En Windows-PC starter på TTL=128, og hver ruter trekker fra 1. Svar med TTL=128 kommer fra samme LAN, 127 fra ett ruterhopp unna og 126 fra to ruterhopp unna. En Cisco-ruter starter på 255.

**Hvordan `tracert` virker:** `tracert` sender pakker der TTL øker med 1 for hver runde. Hver ruter trekker 1 fra TTL, og når TTL blir 0, sender ruteren en melding («Time Exceeded») tilbake. Slik kommer hver ruter på veien fram i listen.
- R1 svarer med gateway-adressen 192.168.10.1.
- R2 svarer med adressen på WAN-porten der pakken kom inn (10.0.0.2).
- Switchene vises ikke, fordi de jobber på lag 2 og ikke endrer TTL.

  ## 8. Simulation Mode

Da alt virket i Realtime Mode, brukte jeg Simulation Mode til tre tester. I Simulation Mode går pakkene ett steg om gangen, og jeg kan klikke på en hendelse i Event List og se hva som skjer på hvert OSI-lag (*OSI Model* og *PDU Details*).

Slik gjorde jeg det:
1. Trykket **Simulation** nederst til høyre.
2. Satte **Edit Filters** til bare protokollene testen handlet om.
3. Lagde trafikken med **Add Simple PDU** (ping) eller nettleseren.
4. Gikk gjennom pakkene med ⏭ eller Play.

> **Merk om adressene:** Etter at jeg åpnet filen på nytt, fikk ADM-PC1 og ADM-PC2 motsatte adresser fra DHCP: ADM-PC1 har nå **192.168.10.12** og ADM-PC2 **192.168.10.11**. Det så jeg med `ipconfig`. Adressene i 7.3 er oppdatert, men testene i 7.5 ble gjort før byttet. Med DHCP kan klientene få en ny adresse, og det er grunnen til at servere og gatewayer har fast adresse.

**MAC-adressene som dukker opp i testene:**

| Enhet | MAC-adresse |
|---|---|
| ADM-PC1 | 00D0.BA9A.897D |
| ADM-PC2 | 0000.0CB7.429A |
| R1 G0/0 | 000C.85E1.6B01 |
| R1 G0/2 | 000C.85E1.6B03 |
| R2 G0/0 | 0001.42DE.3D01 |
| SALG-PC1 | 0004.9AD7.7E25 |
| SERVER01 | 00D0.BCA4.AB9A |

### S1 – To klienter i samme LAN (ARP og ICMP)

- **Mål:** Se hvordan en PC finner MAC-adressen til en annen PC i samme nett før den kan pinge.
- **Slik gjorde jeg det:**
  1. Tømte ARP-tabellen på ADM-PC1 med `arp -d`. `arp -a` svarte «No ARP Entries Found».
  2. Satte filteret til ARP og ICMP.
  3. Sendte en ping med Add Simple PDU fra ADM-PC1 til ADM-PC2.
- **Det jeg forventet:**
  - ADM-PC1 sender et ARP-spørsmål til alle.
  - Switchen sender det ut på alle portene.
  - Bare ADM-PC2 svarer.
  - Etterpå går pingen (ICMP) direkte mellom PC-ene uten R1.
- **Det jeg så:**
  1. Det lå to pakker klare hos ADM-PC1: ICMP og ARP. ICMP måtte vente på ARP.
  2. **ARP Request:** Rammen gikk fra `00D0.BA9A.897D` (ADM-PC1) til **`FFFF.FFFF.FFFF`** (alle), med teksten «ARP Packet Src. IP: 192.168.10.12, Dest. IP: 192.168.10.11». ADM-PC1 spurte altså: «Hvem har 192.168.10.11?»
  3. SW1-ADM sendte ARP-spørsmålet **både til ADM-PC2 og til R1** (to hendelser på samme tid, 0.002).
  4. **R1 kastet spørsmålet.** Packet Tracer forklarte det slik: «The ARP request's target IP address does not match the receiving port's IP address» og «The ARP process drops the frame».
  5. **ARP Reply:** ADM-PC2 svarte direkte til ADM-PC1, fra `0000.0CB7.429A` til `00D0.BA9A.897D`, med «Src. IP: 192.168.10.11, Dest. IP: 192.168.10.12».
  6. Så gikk ICMP **Echo Request (type 8)** til ADM-PC2 og **Echo Reply (type 0)** tilbake. Svaret kom fram med TTL 128, og R1 var ikke med.
  7. Etterpå viste `arp -a` på ADM-PC1: `192.168.10.11  0000.0cb7.429a  dynamic`.

**Konklusjon:** I samme LAN brukes MAC-adresser og switchen. ARP-spørsmålet går til alle (kringkasting), også til R1, men bare den som har IP-adressen svarer. Svaret går bare til den som spurte. PC-en husker svaret i ARP-tabellen, så neste ping trenger ikke ARP. Gatewayen brukes ikke når målet er i samme nett.

### S2 – Fra Administrasjon til Salg gjennom begge ruterne

- **Mål:** Følge en pakke gjennom R1 og R2 og se hvordan routing virker i praksis.
- **Slik gjorde jeg det:**
  1. Satte filteret til ARP og ICMP.
  2. Sendte en ping med Add Simple PDU fra ADM-PC1 til SALG-PC1.
  3. Åpnet pakken hos R1 og hos SALG-PC1.
  4. Sendte en ping til, for å se hele turen når ARP var ferdig.
- **Det jeg forventet:**
  - ADM-PC1 ser at målet er i et annet nett og spør med ARP etter gatewayen, ikke etter SALG-PC1.
  - R1 finner 192.168.40.0/24 i rutetabellen og sender pakken ut på S0/0/0 til R2.
  - R2 leverer pakken til SALG-PC1.
  - IP-adressene er de samme hele veien, men rammen byttes på hver strekning, og TTL går ned med 1 i hver ruter.
- **Det jeg så, første ping:**
  1. ADM-PC1 sendte **ARP for 192.168.10.1 (gatewayen)**, ikke for SALG-PC1. SW1-ADM sendte det ut på Fa0/2 og Gig0/1, og R1 svarte.
  2. **Hos R1** kom ICMP-pakken inn på **GigabitEthernet0/0** som en Ethernet-ramme (`00D0.BA9A.897D >> 000C.85E1.6B01`), fra 192.168.10.12 til 192.168.40.11.
     - Packet Tracer skrev: «The device looks up the destination IP address in the routing table».
     - Pakken gikk ut på **Serial0/0/0** som en **HDLC-ramme**, med samme IP-adresser og **TTL 254** (255 − 1).
  3. **Hos R2:** R2 visste ikke MAC-adressen til SALG-PC1, så den sendte et ARP-spørsmål i Salg-nettet. SW4-SALG sendte det til både SALG-PC1 og SALG-PC2, og SALG-PC1 svarte.
  4. Den første pingen kom ikke lenger enn til R2 mens ARP pågikk. Det er derfor den første pingen mellom nett ofte får «Request timed out».
- **Det jeg så, andre ping:**
  1. Nå var alle MAC-adressene lært. Pakken gikk **ADM-PC1 → SW1-ADM → R1 → R2 → SW4-SALG → SALG-PC1** og samme vei tilbake (tid 15.045–15.055), uten ARP.
  2. **Hos SALG-PC1** kom ICMP **type 8** inn fra 192.168.10.12 med **TTL 253** (255 − 2 rutere). Rammen kom fra R2 sin G0/0 (`0001.42DE.3D01 >> 0004.9AD7.7E25`). SALG-PC1 sendte **type 0** (Echo Reply) tilbake.

  **Konklusjon:**
- IP-adressene sier hvem som skal ha pakken hele veien. MAC-adresser og rammetype gjelder bare én strekning om gangen: Ethernet i LAN-ene og HDLC på seriekabelen.
- Hver ruter ser i rutetabellen, trekker 1 fra TTL og lager en ny ramme.
- En PC trenger bare MAC-adressen til gatewayen for å nå et annet nett.
- Svaret kom tilbake fordi R2 har en statisk rute til 192.168.10.0/24.

  ### S3 – Intranettsiden med DNS-navn (DNS og HTTP)

- **Mål:** Se at det å åpne én nettside faktisk bruker flere tjenester og porter.
- **Slik gjorde jeg det:**
  1. Satte filteret til DNS, TCP og HTTP.
  2. Skrev `http://intranett.fjordtek.local` i nettleseren på SALG-PC1 og trykket Go.
- **Det jeg forventet:**
  1. Et DNS-spørsmål går til 192.168.30.10 på UDP-port 53.
  2. Et DNS-svar kommer tilbake.
  3. Et TCP-håndtrykk går mot port 80.
  4. En HTTP-forespørsel går til serveren, og et HTTP-svar med nettsiden kommer tilbake.
- **Det jeg så:**
  1. **Det første DNS-spørsmålet** gikk SALG-PC1 → SW4-SALG → R2 → R1 og stoppet der. Trolig måtte R1 først finne MAC-adressen til SERVER01 med ARP, men ARP var filtrert bort i denne testen, så det så jeg ikke. Etter ca. 15 sekunder sendte SALG-PC1 et **nytt DNS-spørsmål**, og det kom fram.
  2. **DNS hos SERVER01:** Lag 7 DNS, **UDP fra port 1025 til port 53**, fra 192.168.40.11 til 192.168.30.10. Svaret gikk fra **port 53** tilbake til port 1025.
  3. **TCP hos SERVER01:** Pakken kom inn med **TCP fra port 1025 til port 80**. Svaret ut hadde **kildeport 80, målport 1025, flaggene SYN+ACK** (0b00010010), Sequence 0 og Acknowledgement 1. Det er andre del av treveis-håndtrykket.
  4. **HTTP hos SERVER01:** Lag 7 HTTP kom inn på **TCP-port 80**, og HTTP-svaret med nettsiden gikk ut fra port 80 til port 1025.
  5. Nettleseren på SALG-PC1 viste siden **«FjordTek Intranett»**.

**Konklusjon:** Når man åpner én nettside, skjer det tre ting etter hverandre:
1. DNS (UDP 53) finner IP-adressen.
2. Et TCP-håndtrykk mot port 80 setter opp forbindelsen.
3. HTTP henter selve siden.

## 9. Feilsøking

### 9.1 Metode og verktøy

Når noe ikke virker, følger jeg fem steg: **symptom → hypotese → test → funn → løsning**. Jeg tester nedenfra og opp og endrer bare én ting om gangen. Hvis en test feiler, vet jeg at alt under den virker, og da blir det lettere å finne feilen.

| Ledd i kjeden | Typiske tester |
|---|---|
| Fysisk forbindelse | Grønne prikker på kablene, `show ip interface brief` |
| IP-adresse og maske | `ipconfig /all`: Riktig nett og maske? En adresse som begynner på 169.254 betyr at DHCP ikke svarte. |
| Gateway og routing | `ping` til gatewayen, `tracert`, `show ip route` |
| Tjeneste | Test tjenesten med IP-adresse, og sjekk at tjenesten er slått på |
| Navn (DNS) | `nslookup`, test med navn |

| Verktøy | Hva det svarer på |
|---|---|
| `ipconfig /all` | Har maskinen riktig IP-adresse, maske, gateway og DNS-server? Kom innstillingene fra DHCP? |
| `ping` | Kommer jeg fram til en adresse, og kommer svaret tilbake |
| `tracert` | Hvilken vei går pakkene, altså gjennom hvilke rutere |
| `show ip interface brief` | Er portene på ruteren oppe, og har de riktig IP-adresse |
| `show ip route` / `show ip route static` | Hvilke nett kjenner ruteren, og hvor sender den pakkene |
| `show running-config` | Hva er faktisk konfigurert på ruteren akkurat nå |
| `show ip dhcp binding` | Hvilke klienter har fått adresse fra ruteren |
| `nslookup` | Blir navnet gjort om til riktig IP-adresse |
| Simulation Mode | Hva skjer med en pakke, steg for steg, i hver enhet |
   
### 9.2 Feil jeg gjorde underveis

| Steg | Symptom | Årsak | Hvordan jeg fant det | Løsning |
|---|---|---|---|---|
| 1 | `interface gigabit ethernet0/0` ga «Invalid input» | Navnet på grensesnittet skal skrives i ett ord | Feilmeldingen i CLI | Skrev `int g0/0` |
| 1 | Poolen het ADMINISTRATJON, og `excluded-address` manglet | Skrivefeil, og jeg hoppet over én linje | `show running-config` | `no ip dhcp pool ADMINISTRATJON`, laget poolen ADMINISTRASJON på nytt og la til `ip dhcp excluded-address 192.168.10.1 192.168.10.10` |
| 3 | Jeg trodde jeg testet serveren, men pinget 192.168.30.1 | .1 er gatewayen (R1), ikke serveren | Svaret hadde TTL=255, altså en ruter | Pinget `192.168.30.10` og fikk 4/4 med TTL=127 |
| 4 | Feil linje på R2: `ip dhcp excluded-address 192.168.40.1 255.255.255.0` | Jeg skrev nettmasken i stedet for siste adresse. Kommandoen tar første og siste adresse. | `show running-config` | `no` foran den feile linjen, og så `ip dhcp excluded-address 192.168.40.1 192.168.40.10` |
| 4 | Poolen het `salg` med små bokstaver | Jeg ville at navnet skulle være likt i hele dokumentasjonen | `show running-config` | Slettet poolen med `no ip dhcp pool salg` og laget den på nytt som SALG |
| 5 | R2 manglet ruten til Support (192.168.20.0) | Jeg skrev ruten til 192.168.10.0 to ganger | Gikk gjennom kommandoene i CLI | La til `ip route 192.168.20.0 255.255.255.0 10.0.0.1` og sjekket med `show ip route static`. Da viste den tre S-ruter. |
| 6 | DNS-posten lå inne, men DNS Service sto på **Off** | Tjenesten var ikke slått på | Sjekket Services → DNS på SERVER01 | Satte DNS Service på On |
| 6 | Det første `nslookup`-forsøket fra ADM-PC1 fikk timeout | Trolig at DNS ikke var helt klar første gang, eller ARP (jeg vet ikke sikkert) | Feilmeldingen i ledeteksten | Det andre forsøket svarte 192.168.30.10, og `ping` med navn virket |

**Det jeg lærte av feilene:** De fleste feilene var små skrivefeil eller at jeg sto i feil modus. Det lønte seg å lese prompten og feilmeldingen, og å bruke `show running-config` og `show ip route` i stedet for å gjette. Fordi jeg testet etter hvert steg, visste jeg alltid omtrent hvor feilen var.

## 10. Akseptansetest

| AT | Krav | Test | Forventet resultat | Faktisk resultat | Status |
|---|---|---|---|---|---|
| AT5 | K5 | Statiske ruter på R1 og R2 | R1: rute til 192.168.40.0/24 via 10.0.0.2. R2: ruter til 192.168.10.0, .20.0 og .30.0 via 10.0.0.1. | R1: `ip route 192.168.40.0 255.255.255.0 10.0.0.2` er lagt inn og lagret. R2: `show ip route static` viste tre S-ruter via 10.0.0.1. | ✅ Bestått |
| AT6 | K5 | `ping` fra ADM-PC1 til SALG-PC1, og mellom nettene på hovedkontoret | Svar fra alle nettene | ADM-PC1 → SALG-PC1: 4/4 med TTL=126. SUP-PC2 → ADM-PC1: TTL=127. ADM-PC1 → SERVER01: 4/4 med TTL=127. | ✅ Bestått |
| AT7 | K5 | `tracert` fra ADM-PC1 til SALG-PC1 | 3 hopp: 192.168.10.1 → 10.0.0.2 → SALG-PC1 | 3 hopp: 192.168.10.1 → 10.0.0.2 → 192.168.40.11 | ✅ Bestått |
| AT8 | K6 – DHCP | IP-innstillingene på PC-ene i hvert klientnett | Adresse fra .11 og oppover, riktig gateway og DNS-server 192.168.30.10 | Administrasjon fikk .10.11 og .10.12, Support fikk .20.11 og .20.12, og Salg fikk .40.11 og .40.12, alle med riktig gateway. DNS-serveren fra DHCP ble brukt av `nslookup` og nettleseren. | ✅ Bestått |
| AT9 | K6 – DNS | `nslookup intranett.fjordtek.local` fra ADM-PC1 | Svar: 192.168.30.10 | Svar 192.168.30.10 (det første forsøket fikk timeout, det andre virket). `ping intranett.fjordtek.local` ga 4/4. | ✅ Bestått |
| AT10 | K6 – HTTP | Nettleser: `http://intranett.fjordtek.local` fra Administrasjon og Salg | Intranettsiden vises | «FjordTek Intranett» kom opp på ADM-PC1 og på SALG-PC1 | ✅ Bestått |

### 10.1 Samlet vurdering

Seks av seks akseptansetester er bestått (AT5–AT10). Alle fire nettene når hverandre over WAN-linken, klientene får riktig adresse og gateway fra DHCP, og intranettet åpnes med navn fra både Administrasjon og Salg.

Det som ikke gikk helt som forventet, var at den første pakken i noen ping-tester forsvant mens ARP ble løst, og at det første `nslookup`-forsøket fikk timeout. Begge deler var borte da jeg prøvde igjen.

## 11. Oppsummering

### 11.1 Hva jeg har gjort

Jeg bygde FjordTek sitt nettverk i Packet Tracer med to rutere:
- **R1** har tre avdelinger på hovedkontoret.
- **R2** er salgskontoret.

Hver avdeling har sitt eget nett, og PC-ene får IP automatisk med DHCP. Serveren har fast IP. Jeg koblet kontorene sammen med en seriell WAN-link og statiske ruter, og satte opp DNS og en intranettside på serveren. Testene med ping, tracert, nslookup og nettleser viser at alle avdelingene når hverandre og intranettet. Til slutt satte jeg opp Telnet på R1 og styrte ruteren fra ADM-PC1 over nettverket, og jeg fulgte pakkene steg for steg i Simulation Mode (ARP, routing gjennom R1 og R2, DNS, TCP og HTTP).

Jeg bygde nettet i seks steg (se [7.4](#74-byggerekkefølge) og [7.5](#75-slik-bygde-jeg-nettet-steg-16)) og testet etter hvert steg før jeg gikk videre. Jeg skrev alle kommandoene selv.

### 11.2 Hvordan delene henger sammen

Slik henger kjeden **fysisk forbindelse → IP-adresse → gateway/routing → port → tjeneste → test → dokumentasjon** sammen, sett fra SALG-PC1:

1. **Fysisk forbindelse:** Kabelen til SW4-SALG gir link. Switchen lærer MAC-adressen til PC-en og vet hvilken port den sitter på.
2. **IP-adresse:** PC-en roper ut en DHCP Discover til alle. R2 svarer fra poolen SALG og gir PC-en en adresse i 192.168.40.0/24, maske, gateway 192.168.40.1 og DNS-server 192.168.30.10.
3. **Gateway og routing:** Masken viser at 192.168.30.10 er i et annet nett. PC-en sender derfor pakken til gatewayen R2. R2 har en statisk rute til 192.168.30.0/24 via 10.0.0.1 og sender pakken over WAN-linken til R1, som har servernettet koblet direkte til seg.
4. **Port:** DNS-spørsmålet går til UDP-port 53, og nettsiden hentes fra TCP-port 80.
5. **Tjeneste:** DNS på SERVER01 svarer med 192.168.30.10, og HTTP sender intranettsiden. Svarene kommer tilbake fordi serveren har riktig gateway og R1 har en rute til 192.168.40.0/24.
6. **Test og dokumentasjon:** Jeg testet hvert ledd for seg med `show`-kommandoer, `ping`, `tracert`, `nslookup` og nettleser. Jeg fulgte pakkene i Simulation Mode, og testet til slutt mot kravene i akseptansetesten.

### 11.3 Videre arbeid

Nettet virker, men det har noen svakheter. Dette ville jeg forbedret, med det viktigste først:

**Sikkerhet**
- **SSH i stedet for Telnet.** Telnet sender passordet i klartekst, mens SSH krypterer hele forbindelsen.
- **ACL (tilgangslister).** I dag kan alle nå alt. Med ACL kan bare Administrasjon fjernstyre ruterne, og Salg får bare bruke DNS og HTTP mot servernettet.
- **Port security på switchene.** Hver port låses til en kjent maskin, og ubrukte porter slås av, slik at ingen kan plugge inn sin egen PC.

**Struktur**
- **VLAN med router-on-a-stick.** Én switch kan deles i flere VLAN i stedet for én switch per avdeling. Da blir det enklere å legge til nye avdelinger.
- **Sentral DHCP på SERVER01** med DHCP-relay (`ip helper-address`) på ruterne, så alle poolene ligger på ett sted.

**Robusthet**
- **Ekstra WAN-link og OSPF.** I dag er det bare én link mellom kontorene. Går den ned, er Salg avskåret fra serveren. Med to linker og OSPF finner ruterne en ny vei automatisk, og OSPF lærer rutene selv.
- **Raskere WAN-link.** 64 kbit/s ga 16–22 ms. En fiberforbindelse ville vært mye raskere.

**Flere tjenester**
- **Internett med NAT**, slik at de private adressene kan nå internett.
- **Trådløst nett**, e-post og backup på serveren.

**Drift**
- **Backup av konfigurasjonen** på ruterne.
- **NTP og Syslog**, så alle enheter har riktig tid og loggene samles på ett sted.
- **SLA for intranettet:** hvor mye intranettet skal være oppe, og hvor raskt feil skal fikses.
## Kilder og hjelpemidler

- Google
- Youtube
- Cisco Packet Tracer og Cisco IOS-dokumentasjon
- AI-hjelpemiddel: Claude, forklare kommandoer og feilmeldinger, og hjelpe meg å skrive strukturert i Github ReadMe.
-  
