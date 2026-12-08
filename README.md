# Diplomová práca: IoT platforma GLIDER

Stránka diplomovej práce. Sú tu aktuálne verzie textu a prezentácie, stav práce a odkazy na materiály k predmetu Projektový seminár 2.

**Autor:** Bc. Nikolas Gubančok
**Školiteľ:** RNDr. Jozef Šiška, PhD.
**Pracovisko:** Katedra aplikovanej informatiky, FMFI UK, Bratislava
**Študijný program:** Aplikovaná informatika
**Jazyk práce:** angličtina
**Stav k:** 8. decembru 2026

---

## O čom je práca

GLIDER je kontrolér so štyrmi vstupmi, dvoma reléovými výstupmi a až desiatimi teplomermi, ktorý sa pripája do cloudu cez mobilnú sieť LTE-M. Má nahradiť staršie GSM kontroléry ovládané cez SMS a prezvonenie, pretože operátori 2G siete vypínajú. V bakalárskej práci vznikol softvér platformy so simulovanými zariadeniami. Diplomová práca má tri ciele:

1. Napísať firmvér pre skutočný hardvér (Nordic nRF9151, Zephyr RTOS, nRF Connect SDK).
2. Vybrať protokol medzi zariadením a cloudom na základe merania na reálnej sieti, nie odhadom (MQTT cez TLS oproti CoAP cez DTLS).
3. Zabezpečiť zariadenie a jeho spojenie s cloudom.

---

## Materiály

| Čo | Súbor | Poznámka |
|---|---|---|
| **Text práce (PDF)** | [`diplomovka.pdf`](./diplomovka.pdf) | Preklad z 8. decembra 2026, LaTeX, s titulnými stranami, abstraktmi, obsahom a literatúrou |
| **Prezentácia na predobhajobu (PPTX)** | [`predobhajoba.pptx`](./predobhajoba.pptx) | 12 slajdov v angličtine, 11. decembra 2026 |
| Graf z nočných meraní (PDF) | [`longrun-histogram.pdf`](./longrun-histogram.pdf) | Čas od odoslania príkazu po jeho potvrdenie, CoAP a MQTT, obrázok 6.1 v práci |

Staršie materiály z letného semestra (máj 2026, ešte s MQTT): [`thesis_project.pdf`](./thesis_project.pdf) a [`glider_thesis.pptx`](./glider_thesis.pptx).

---

## Stav textu

Práca má sedem kapitol, úvod, záver a dve prílohy. Názvy všetkých kapitol a podkapitol sú v obsahu PDF.

| Kapitola | Stav |
|---|---|
| Introduction | osnova |
| 1 Background and related work | **napísaná** (mobilný IoT a vypínanie 2G, LTE-M a NB-IoT, MQTT a CoAP, DTLS, príbuzné zariadenia, GLIDER pred touto prácou) |
| 2 Hardware platform and software stack | **napísané** časti 2.1 až 2.3 (nRF9151, Zephyr RTOS, nRF Connect SDK); zvyšok rozpísaný (Trusted Firmware-M, bezpečný štart a aktualizácie firmvéru, Lua, serverová strana) |
| 3 Goals and methodology | osnova |
| 4 Design | osnova |
| 5 Implementation | osnova |
| 6 Research and results | **napísané** časti 6.1 až 6.9 (porovnanie CoAP a MQTT); merania spotreby, funkčné a bezpečnostné testy ešte chýbajú |
| 7 Discussion | osnova |
| Conclusion | osnova |

Kapitoly 1 a 2 sú v PDF na stranách 3 až 17, výskumná kapitola 6 na stranách 25 až 32.

---

## Implementácia a výsledky

Firmvér beží na vývojovej doske nRF9151 DK na reálnej sieti LTE-M (SIM karta 1NCE):

- zariadenie komunikuje s cloudom cez CoAP a DTLS 1.2 s vlastným kľúčom (PSK), ktorý je uložený v modeme,
- príkaz z webovej aplikácie zariadenie potvrdí, nastavenia a skripty si sťahuje podľa revízie,
- vstupy, výstupy a 1-Wire teplomery, alarmy, automatizácie, kalendár a používateľské skripty v jazyku Lua,
- aktualizácia firmvéru cez sieť (MCUboot), pri neúspechu sa zariadenie vráti k predchádzajúcej verzii,
- cloud (Go, SQLite) a webová aplikácia (SvelteKit), alarmy chodia na telefón ako push notifikácie.

Výsledky merania, pre ktoré sme prešli z MQTT na CoAP (kapitola 6 práce):

| Test | CoAP cez DTLS | MQTT cez TLS |
|---|---|---|
| Nočný beh, doručené príkazy | 135 zo 135 | 123 zo 123 |
| Nočný beh, medián času príkazu | 661 ms | 798 ms |
| Príkaz pre spiace zariadenie (PSM) | potvrdený za 469 ms, bez nového handshaku | stratený, zotavenie trvalo asi 35,8 s |
| Dáta na jedno zobudenie | asi 0,25 kB | asi 1,4 kB (s novým pripojením) |
| Správa 8 kB zo servera | 2,71 s (po blokoch) | 2,07 s (po obmedzení TLS záznamov na 1 kB) |
| Reštart servera | 21 až 35 s (po úprave) | asi 6 s |

Zdrojový kód firmvéru, cloudu a webovej aplikácie je v internom GitLabe firmy HARDWARIO, preto tu nie je.

---

## Kľúčové články

1. **Hahm, O., Baccelli, E., Petersen, H., Tsiftes, N.** (2016). Operating Systems for Low-End Devices in the Internet of Things: A Survey. *IEEE Internet of Things Journal*, 3(5), 720-734. https://doi.org/10.1109/JIOT.2015.2505901
2. **Lauridsen, M., Kovács, I. Z., Mogensen, P., Sørensen, M., Holst, S.** (2016). Coverage and Capacity Analysis of LTE-M and NB-IoT in a Rural Area. *IEEE 84th Vehicular Technology Conference (VTC-Fall)*. https://doi.org/10.1109/VTCFall.2016.7880946
3. **Martinez, B., Adelantado, F., Bartoli, A., Vilajosana, X.** (2019). Exploring the Performance Boundaries of NB-IoT. *IEEE Internet of Things Journal*, 6(3), 5702-5712. https://doi.org/10.1109/JIOT.2019.2904799
4. **Dizdarević, J., Carpio, F., Jukan, A., Masip-Bruin, X.** (2019). A Survey of Communication Protocols for Internet of Things and Related Challenges of Fog and Cloud Computing Integration. *ACM Computing Surveys*, 51(6), 1-29. https://doi.org/10.1145/3292674

Úplný zoznam literatúry je na konci PDF.

---

## Kalendár

### Splnené úlohy (stav z mája 2026)

- [x] Analýza zadania a hardvérovej platformy (nRF9151 SiP)
- [x] Návrh modulárnej firmvérovej architektúry (3 vlákna + system workqueue)
- [x] Skeleton projektu v nRF Connect SDK, build pre `nrf9151dk/nrf9151/ns` (TF-M)
- [x] Perzistencia nastavení cez Zephyr NVS settings subsystem
- [x] Shell rozhranie pre debug a manuálne testovanie
- [x] LTE-M pripojenie cez Connection Manager (asynchrónne, non-blocking)
- [x] Synchronizácia času z modemu (UTC)
- [x] MQTT klient nad `net/mqtt.h` s runtime-configurable parametrami z NVS
- [x] Auto-reconnect s exponenciálnym backoff (1 s → 5 min)
- [x] Last Will and Testament (retained offline status)
- [x] JSON-RPC 2.0 builder a parser (cJSON)
- [x] Publikovanie `device_status` (retained) s telemetriou z modemu
- [x] Periodický `device_report` (configurable interval)
- [x] GPIO výstupy out1, out2 + handler pre `set_output` RPC
- [x] Prijímanie `update_settings` z cloudu + persistence do NVS
- [x] SAADC vstupy in1 až in4 (12-bit ADC v `device_report`)
- [x] Štúdium 3 vedeckých článkov o bezpečnosti IoT firmvéru
- [x] Návrh prezentácie a sprievodného textu pre obhajobu

### Splnené úlohy od mája 2026

Firmvér, funkcie zariadenia:

- [x] Prvé pripojenie na reálnu sieť LTE-M so SIM kartou 1NCE (jún 2026)
- [x] Prahové alarmy vstupov (`device_alert` pri prekročení limitu)
- [x] 1-Wire teplomery DS18B20 (t1 až t10), rozlíšené podľa 64-bitového čísla
- [x] Digitálny a analógový režim vstupov na tých istých pinoch
- [x] Režim počítadla impulzov na vstupoch
- [x] Automatizácie (pravidlá udalosť → akcia) priamo na zariadení
- [x] Kalendárne plánovanie akcií
- [x] Používateľské skripty v jazyku Lua v sandboxe (24 KiB pamäte, 5 s na jeden beh)
- [x] Správy zo skriptu do cloudu (`glider.uplink()`), cieľ registruje administrátor
- [x] Hardvérový watchdog a riadený reštart s rozlúčkovou správou
- [x] Zisťovanie schopností hardvéru (zariadenie hlási, čo má osadené)
- [x] Zariadenie neposiela hotové texty, iba kľúč správy, vetu skladá cloud podľa jazyka čitateľa

Firmvér, platforma a aktualizácie:

- [x] Prechod na nRF Connect SDK 3.4.0 a Zephyr 4.4.0
- [x] Zavádzač MCUboot a zostavenie cez sysbuild so statickým rozložením pamäte flash
- [x] Aktualizácia firmvéru cez sieť (nRF Cloud powered by Memfault), obraz podpísaný ECDSA P-256
- [x] Potvrdenie nového firmvéru až po 10 minútach behu s funkčným spojením, inak sa MCUboot vráti k predchádzajúcej verzii
- [x] Refaktoring firmvéru v siedmich fázach (október 2026)
- [x] Testy firmvéru na počítači (host testy) a kontrola, že sa obraz zmestí do slotu

Výskum a spojenie zariadenia s cloudom:

- [x] Vlastný CoAP server a MQTT broker v jazyku Go na meranie
- [x] Merania CoAP cez DTLS a MQTT cez TLS na reálnej sieti LTE-M a NB-IoT (október 2026): ticho a spánok, príkazy z cloudu, nočné behy, príkaz pre spiace zariadenie, dáta na zobudenie, veľké správy, reštart servera
- [x] Overenie, čo podporuje modem (DTLS 1.2, Connection ID, uloženie relácie pred spánkom, limity 1 kB a 2 kB)
- [x] Rozhodnutie prejsť z MQTT na CoAP (2. novembra 2026)
- [x] Nový protokol spojenia: JSON-RPC 2.0 cez CoAP a DTLS 1.2, správy do 1000 bajtov, väčšie dokumenty po blokoch
- [x] Vlastný kľúč (PSK) pre každé zariadenie, uložený v modeme, na serveri sa dá zrušiť
- [x] Fronta príkazov na serveri, doručenie cez Observe a potvrdenie každého príkazu zariadením
- [x] Nastavenia a skript sa sťahujú podľa revízie
- [x] Heartbeat 120 s a nový handshake hneď po prvom neúspešnom heartbeate
- [x] Čas zo servera v každej odpovedi na stavovú správu
- [x] Režim `low_power`: PSM, zobudenie, odoslanie zadržaných meraní a vyzdvihnutie čakajúcich príkazov
- [x] Výrobné nahrávanie identity: IMEI ako identifikátor, claim token a QR kód, registrácia zariadenia ešte pred prvým zapnutím

Bezpečnosť:

- [x] Štyri revízie (firmvér, cloud, webová aplikácia, CLI) v októbri 2026: 189 nálezov, 176 opravených
- [x] Revízia spojenia cez CoAP a nasadenia na server (november 2026)
- [x] Rozpočet požiadaviek a uložených dát pre každé zariadenie na serveri
- [x] Obmedzenie počtu handshakov, ktoré server spracúva naraz
- [x] Výstup sa dá prepnúť najviac šesťkrát za minútu, zápisy do pamäte flash majú vlastný rozpočet
- [x] Návrat k predchádzajúcemu APN, ak sa zariadenie s novým nepripojí
- [x] Namiesto pôvodne plánovaného MQTTS s X.509 a ACL na brokeri je spojenie zabezpečené cez DTLS s PSK

Cloud, webová aplikácia a nástroje:

- [x] Prepis cloudu z Node.js a MongoDB do jazyka Go so SQLite
- [x] Živé udalosti do prehliadača cez WebSocket a alarmy na telefón cez Web Push
- [x] Webová aplikácia v SvelteKit ako PWA: prehľad zariadení, nastavenia, automatizácie, kalendár, editor skriptov
- [x] Zjednodušené zobrazenie pre bežného používateľa (miesta, miestnosti, dlaždice, história hodnôt, sprievodca pridaním zariadenia)
- [x] Priestory (spaces) s rolami, časovo obmedzený prístup a API tokeny s rozsahom práv
- [x] Šablóny nastavení pre jedno aj viac zariadení
- [x] Webhooky, cez ktoré sa dajú pripojiť SMS a volania tretích strán
- [x] Nástroj `glider` pre príkazový riadok a MCP server
- [x] Virtuálne zariadenie so scenármi na testovanie bez hardvéru
- [x] Jednotkové, integračné a e2e testy (Go, vitest, Playwright) a fuzz testy pre kód, ktorý číta nedôveryhodný vstup
- [x] Nasadenie na server (Caddy s Let's Encrypt, denná záloha)

Text práce a seminár:

- [x] Kapitola 1 (teória a súvisiace práce)
- [x] Časti 2.1 až 2.3 (nRF9151, Zephyr RTOS, nRF Connect SDK)
- [x] Časti 6.1 až 6.9 (výskumná kapitola, porovnanie CoAP a MQTT) s grafom a tabuľkami
- [x] Štúdium ďalších článkov (Hahm 2016, Lauridsen 2016, Martinez 2019, Dizdarević 2019 a iné)
- [x] Prezentácia na predobhajobu (12 slajdov)

### Plánované úlohy

- [ ] Zvyšok kapitoly 2 (Trusted Firmware-M, bezpečný štart a aktualizácie firmvéru, Lua, serverová strana)
- [ ] Kapitoly 3, 4 a 5 (ciele a metodika, návrh, implementácia)
- [ ] Meranie spotreby skutočným meraním prúdu (zatiaľ je náboj len vypočítaný)
- [ ] Vyhodnotenie PSM a eDRX na sieťach viacerých operátorov v kapitole 6
- [ ] Fronta správ počas výpadku spojenia (overiť a popísať)
- [ ] Bezpečnostné a funkčné testy v kapitole 6
- [ ] **Bezpečnosť:** Podpis firmvéru vlastným kľúčom namiesto vzorového z SDK
- [ ] **Bezpečnosť:** Ochrana pred návratom k staršej verzii firmvéru
- [ ] **Bezpečnosť:** Uzamknutie ladiaceho portu pri výrobe
- [ ] **Bezpečnosť:** Podpisovanie používateľských skriptov
- [ ] Citácia použitia AI v literatúre
- [ ] Diskusia, úvod, záver a abstrakty
- [ ] Finalizácia textu diplomovej práce
- [ ] Príprava obhajoby
