---
marp: true
title: Antennák és tápvonalak
author: Urbán Dániel
paginate: true
theme: gaia
math: mathjax
class: lead
---

# Antennák és tápvonalak

---

![bg right:40% fit](images/antenna_feladata.svg)

# Antennák feladata

- sugárzás
- vétel
- átalakítás elektromágneses térre

---

![bg right:42% fit](images/antenna_jellemzok.svg)

# Főbb jellemzőik

- impedancia, Ω
_pl: 73 + j43 ohm_
- polarizáció, ─ | ↻↺ 
- nyereség, (dBi, dBd)
- irányítottság, ⏪⏩

---

![bg right:48% fit](images/antenna_tipusok.svg)

# Antenna típusok

- középen táplált félhullámú ~73Ω ~0dBd
- végén táplált félhullámú 2500Ω ~0dBd
- negyedhullámú függőleges ~36Ω 0–2dBd
- parazitaelemes (Yagi-Uda) ~50Ω ~7dBd
- hosszú drót 

---

## effektív kisugárzott teljesítmény 📡

`ERP`=`P`adó−`L`kábel+`G`antenna,dipólhoz képest

`EIRP`=`P`adó−`L`kábel+`G`antenna,izotróphoz képest

`EIRP` (dBm) = `ERP` (dBm) + **2.15 dB**

---

## sugárzási diagramok

[iránykarakterisztika 👀](https://hu.wikipedia.org/wiki/Ir%C3%A1nykarakterisztika)

[diagram 👀](https://utilitiesbunker.com/tools/antenna-visualizer)

---

![bg right:48% fit](images/coax_kabel.svg)

# Tápvonal

- kábel kapcsolja az adót és az antennát
- veszteség és illesztés fontos
- koaxiális kábel a leggyakoribb
- - RG-58, H-155, LMR-400, ...

---

### csillapítás `dB/100m`

|Kábel|~14 MHz|~144 MHz|~433 MHz|
|-----|---:|---:|--:|
|RG-58|~4,9|20,3|~35|
|RG-8X|~3,3|15,4|~28|
|RG-213 / RG-8|~1,8|9,2|~17|
|LMR-400|~1,5|4,9|~8,8|
|Aircell 7|~2,6|7,6|13,6|
|Ecoflex 10|~1,4|4,9|8,9|
|Ecoflex 15|~1,0|3,4|6,1|
|RG-6 (75 Ω)|~2,3|~9|~17|

---

# Csatlakozók ![🖼️](https://www.jefatech.com/cdn/shop/files/Connector_Identifier_for_400.jpg)

| Típus | Impedancia | Tartomány | Jellemző |
|---|---|---|---|
| BNC | 50 Ω | 0-4 GHz | bajonettzár, kis teljesítmény |
| UHF (PL-259) | - | 0-300 MHz | RH-n elterjedt, nagy teljesítmény |
| N | 50 Ω | 0-11 GHz | 300 MHz felett, kis veszteség |
| SMA | 50 Ω | 0-13 GHz | kisméretű, kis teljesítmény |

---

![bg right:38% fit](images/swr_diagram.svg)

# SWR

- állóhullámarány
_standing wave ratio_
- minél kisebb, annál jobb
- $SWR \approx 1$ ideális

Nézzük meg!
[Circuits/Transmission Lines/Termination](https://www.falstad.com/circuit/)

---
![bg right:50% fit](images/balun.svg "4:1")

# Illesztés

- antenna és adó illesztése
- rossz illesztés miatt veszteség és hő
- - antenna talppontjánál hatékony
- - rádió mellett kényelmes

---

## antennahangoló egységek 

- **L-tag:** egy tekercs és egy kondenzátor, egyszerű illesztés
- **Pí-tag:** két kondenzátor és egy tekercs, aszimmetrikus illesztés
- **T-tag:** változtatható tekercs és két kondenzátor, szimmetrikus illesztés
![L](images/L_network.svg "L")![Pi](images/Pi_network.svg "Pi")![T](images/T_network.svg "T")

---

# Összefoglalás

- az antenna a rádió legfontosabb része
- a tápvonal és az illesztés is fontos
- az SWR jelzi az állapotot
