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

### Hotové

- [x] Firmvér na nRF9151 DK: LTE-M, vstupy a výstupy, 1-Wire teplomery, nastavenia v pamäti flash, shell
- [x] Alarmy, automatizácie, kalendár a skripty v jazyku Lua na zariadení
- [x] Merania CoAP cez DTLS a MQTT cez TLS na reálnej sieti (október 2026)
- [x] Prechod spojenia zariadenia z MQTT na CoAP a DTLS s kľúčom pre každé zariadenie (november 2026)
- [x] Režim s nízkou spotrebou (PSM) a príkazy čakajúce na zobudenie zariadenia
- [x] Aktualizácia firmvéru cez sieť s návratom k predchádzajúcej verzii
- [x] Bezpečnostné revízie firmvéru, cloudu, webovej aplikácie a CLI a oprava nálezov (október a november 2026)
- [x] Kapitola 1, časti 2.1 až 2.3 a 6.1 až 6.9 textu práce
- [x] Prezentácia na predobhajobu

### Plánované

- [ ] Zvyšok kapitoly 2 (Trusted Firmware-M, bezpečný štart a aktualizácie firmvéru, Lua, serverová strana)
- [ ] Kapitoly 3, 4 a 5 (ciele a metodika, návrh, implementácia)
- [ ] Meranie spotreby skutočným meraním prúdu (zatiaľ je náboj len vypočítaný)
- [ ] Bezpečnostné a funkčné testy v kapitole 6
- [ ] Podpis firmvéru vlastným kľúčom a uzamknutie ladiaceho portu
- [ ] Diskusia, úvod, záver a abstrakty
- [ ] Obhajoba
