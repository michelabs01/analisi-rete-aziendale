# 🌐 Analisi e Diagnostica di Rete in Ambiente Enterprise

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-Network_Discovery-009688?style=for-the-badge&logo=kalilinux&logoColor=white) ![Tcpdump](https://img.shields.io/badge/Tcpdump-Packet_Capture-FF6F00?style=for-the-badge&logo=linux&logoColor=white) ![Tshark](https://img.shields.io/badge/Tshark-Traffic_Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Nmap](https://shields.io)
![Tcpdump](https://shields.io)
![Tshark](https://shields.io)

Un laboratorio pratico e riproducibile progettato per dimostrare le **operazioni quotidiane di analisi, censimento e diagnostica di rete** all'interno di un'infrastruttura aziendale (*enterprise*).

---

## 🎯 Obiettivo del Progetto e Contesto Aziendale

Nelle infrastrutture IT moderne (SOC, NOC e team di System Administration), avere visibilità completa su ciò che accade nella rete è fondamentale sia per garantire la continuità operativa (*troubleshooting*), sia per prevenire incidenti di sicurezza.

Per simulare un ambiente reale senza rischi e in modo 100% riproducibile, ho utilizzato **Docker** per orchestrare una piccola rete aziendale isolata (`172.28.0.0/24`) composta da tre nodi distinti:
* **`corp-web` (`172.28.0.10`):** Server Web Intranet basato su Nginx (porta `80`).
* **`corp-legacy` (`172.28.0.20`):** Server applicativo interno con servizi legacy esposti sulle porte `8080` e `2222`.
* **`corp-soc-pc` (`172.28.0.100`):** Workstation di analisi dedicata, equipaggiata con gli strumenti standard del settore.

### I 3 Strumenti Utilizzati
1. **Nmap (Network Mapper):** Utilizzato per il censimento degli asset (*asset discovery*), l'individuazione delle porte aperte e il rilevamento di servizi obsoleti o non autorizzati.
2. **tcpdump:** Lo sniffer da riga di comando per eccellenza sui server Linux privi di interfaccia grafica, ideale per catturare pacchetti in tempo reale e diagnosticare anomalie di connessione.
3. **Tshark (Wireshark CLI):** La versione da terminale di Wireshark, indispensabile per filtrare, estrarre metriche e ricostruire flussi applicativi da file di cattura (`.pcap`) in modo rapido e automatizzabile.

---

## 🏗️ Setup dell'Infrastruttura con Docker

Clona il repository, crea la cartella per le catture e avvia l'infrastruttura (requisiti: **Docker** e **Docker Compose**):

```bash
git clone https://github.com
cd analisi-rete-aziendale
mkdir -p captures
docker compose up -d --build
docker compose ps
docker exec -it corp-soc-pc bash
```

**Spiegazione dei flag:**
* **`-d`** (`docker compose up`): avvia i container in background (*detached mode*).
* **`--build`** (`docker compose up`): compila l'immagine della workstation `corp-soc-pc` con `nmap`, `tcpdump` e `tshark` prima dell'avvio.
* **`-i -t`** (`docker exec`): apre una sessione terminale interattiva (`STDIN` + `TTY`) all'interno del container selezionato.

Avvio dei container e verifica dello stato operativo della rete simulata:

```bash
docker compose up -d --build
docker compose ps
```

![Setup Infrastruttura Docker](assets/01-setup-infrastruttura.png)

---

## 🔍 1. Nmap — Censimento Rete e Rilevamento Servizi

Dalla postazione `corp-soc-pc` (`docker exec -it corp-soc-pc bash`), ho eseguito 5 comandi di routine dal più generale al più approfondito:

1. **Ping Scan (`-sn`) — Censimento degli host attivi nella sottorete:**
   Individua quali macchine rispondono nella LAN aziendale senza inviare traffico invasivo sulle porte.
   ```bash
   nmap -sn 172.28.0.0/24
   ```

2. **Fast Scan (`-F`) — Scansione rapida delle 100 porte più comuni:**
   Controllo veloce per identificare i servizi principali attivi sui server individuati.
   ```bash
   nmap -F 172.28.0.10 172.28.0.20
   ```

3. **Service & Version Detection (`-sV`) — Rilevamento software e versioni:**
   Identifica esattamente quale demone gira su ogni porta (es. individuando versioni legacy da aggiornare).
   ```bash
   nmap -sV -p 80,2222,8080 172.28.0.10 172.28.0.20
   ```

4. **Full Port Scan + Default Scripts (`-p- -sC`) — Verifica completa su tutte le 65.535 porte:**
   Esclude la presenza di servizi nascosti o backdoor su porte non standard.
   ```bash
   nmap -p- -sC 172.28.0.20
   ```

5. **SYN Stealth Scan (`-sS -T3`) — Scansione discreta con timing controllato:**
   Invia pacchetti TCP SYN senza completare l'handshake, riducendo l'impatto sui log applicativi.
   ```bash
   nmap -sS -T3 172.28.0.10
   ```

![Scansione Nmap](assets/02-nmap-discovery.png)

---

## 📡 2. tcpdump — Cattura Pacchetti e Diagnostica Live

Comandi operativi per intercettare il traffico direttamente sull'interfaccia di rete (`eth0`) della workstation:

1. **Cattura rapida sull'interfaccia con limite pacchetti (`-i` e `-c`):**
   ```bash
   tcpdump -i eth0 -c 6
   ```

2. **Filtro mirato per Host e Porta senza risoluzione DNS (`-nn`):**
   Evita ritardi DNS e mostra immediatamente gli indirizzi IP e le porte numeriche.
   ```bash
   tcpdump -i eth0 -nn -c 6 host 172.28.0.20 and port 8080
   ```

3. **Ispezione del payload applicativo in chiaro (`-A`):**
   Permette di leggere il contenuto ASCII dei pacchetti non cifrati (header HTTP e risposte API).
   ```bash
   tcpdump -i eth0 -nn -A -c 6 port 8080
   ```

4. **Diagnostica connessioni TCP — Filtro solo flag SYN e RST (`tcp[tcpflags]`):**
   Fondamentale per verificare se un firewall blocca i tentativi di connessione (`SYN`) o se un servizio li rifiuta (`RST`).
   ```bash
   tcpdump -i eth0 -nn -c 4 'tcp[tcpflags] & (tcp-syn|tcp-rst) != 0'
   ```

5. **Salvataggio della cattura su file `.pcap` (`-w`):**
   Registra il traffico su disco per consentire un'analisi forense o approfondita con Tshark/Wireshark.
   ```bash
   tcpdump -i eth0 -nn -w /lab/captures/traffico_aziendale.pcap -c 25
   ```

![Cattura Pacchetti tcpdump](assets/03-tcpdump-capture.png)

---

## 🔬 3. Tshark — Analisi Approfondita da Riga di Comando

Analisi del file `traffico_aziendale.pcap` catturato nello step precedente tramite **Tshark**:

1. **Lettura e riepilogo cronologico del file `.pcap` (`-r`):**
   ```bash
   tshark -r /lab/captures/traffico_aziendale.pcap
   ```

2. **Gerarchia e distribuzione dei protocolli (`-z io,phs`):**
   Restituisce una panoramica percentuale dei protocolli rilevati nella rete (Ethernet, IPv4, TCP, HTTP).
   ```bash
   tshark -r /lab/captures/traffico_aziendale.pcap -q -z io,phs
   ```

3. **Estrazione mirata di campi specifici con filtro display (`-Y` e `-T fields`):**
   Isola IP sorgente, IP destinazione, metodo HTTP, URI richiesta e codice di stato della risposta.
   ```bash
   tshark -r /lab/captures/traffico_aziendale.pcap -Y "http" -T fields -e ip.src -e ip.dst -e http.request.method -e http.request.uri -e http.response.code
   ```

4. **Matrice delle conversazioni TCP (`-z conv,tcp`):**
   Identifica quali coppie di host scambiano più traffico in termini di frame e byte.
   ```bash
   tshark -r /lab/captures/traffico_aziendale.pcap -q -z conv,tcp
   ```

5. **Ricostruzione completa dello stream applicativo (`-z follow,tcp,ascii,0`):**
   Ricompone l'intero dialogo client-server in formato leggibile.
   ```bash
   tshark -r /lab/captures/traffico_aziendale.pcap -q -z follow,tcp,ascii,0
   ```

![Analisi Tshark](assets/04-tshark-analysis.png)

---

## 🧹 Pulizia dell'Ambiente

Al termine delle attività di analisi, l'intera infrastruttura può essere spenta e rimossa con un singolo comando senza lasciare residui sul sistema host:

```bash
docker compose down
```
