<p align="center">
  <img src="images/banner.png" alt="IT2 - Modular Autodarts Scoring System" width="800">
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.de.md">Deutsch</a> &nbsp;·&nbsp; <b>Nederlands</b>
</p>

<h3 align="center">Welkom bij IT2</h3>

<p align="center">
  Een slanke, zonder supports printbare camera-ring voor <b>Autodarts</b>, met verborgen kabelgeleiding.<br>
  Past op de <b>Winmau Plasma</b>, de <b>Target Corona</b> of de <b>IT2 DIY-ring</b>.
</p>

<p align="center">
  <a href="https://makerworld.com/en/models/1334165"><img src="https://img.shields.io/badge/Download-Makerworld-00AE42?style=for-the-badge&logo=bambulab&logoColor=white" alt="Download op Makerworld"></a>
  <a href="https://discord.com/invite/pZAjmwV5kE"><img src="https://img.shields.io/badge/Discord-Word%20lid-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Word lid van de Discord"></a>
  <a href="BASEPLATE.nl.md"><img src="https://img.shields.io/badge/Optioneel-Baseplate%20Handleiding-555555?style=for-the-badge" alt="Baseplate Handleiding"></a>
</p>

<table align="center">
  <tr>
    <td><img src="images/00_thumbnails/plasma.jpg" width="260" alt="IT2 op een Winmau Plasma"></td>
    <td><img src="images/00_thumbnails/diy.jpg" width="260" alt="IT2 met de DIY-lichtring"></td>
    <td><img src="images/00_thumbnails/corona.jpg" width="260" alt="IT2 op een Target Corona"></td>
  </tr>
</table>

### Waarom IT2?

- **Ultraslank** - de DIY-ring is ongeveer 30% slanker dan andere ontwerpen, zonder lichtlekken
- **Eén soort schroef** - slechts 12× M4-schroeven voor het hele hoofdsysteem
- **Jij kiest** - stevige **heat insert**-versie of snelle **self-tapping**-versie
- **Verborgen kabels** - door de armen geleid, past zonder aanpassing op standaard voedingspluggen
- **Zonder supports** - alle onderdelen printen zonder supports
- **Baseplate met geluidsdemping** - optionele [baseplate](BASEPLATE.nl.md) met TPU-dempers die trillingen uit de muur houden

<details>
<summary><b>Afmetingen</b> (klik om uit te klappen)</summary>
<br>
<a href="images/01_overview/dimensions.png"><img src="images/01_overview/dimensions.png" width="600" alt="afmetingen"></a>
</details>

> 💬 *Eenmansproject - de documentatie is deels met AI gemaakt (ook deze vertaling) en wordt nog bijgeschaafd. Iets onduidelijk? Laat het me weten op [Discord](https://discord.com/invite/pZAjmwV5kE).*

## Inhoud
1. [Wat heb je nodig](#1-wat-heb-je-nodig)
2. [Camera-armen](#2-camera-armen)
3. [Kies je ring](#3-kies-je-ring)
4. [Camera-oriëntatie](#4-camera-oriëntatie)
5. [Wandmontage](#5-wandmontage)
6. [Tips](#6-tips)
7. [Elektronica & FAQ](#7-elektronica--faq)
8. [Licentie](#8-licentie)

---

## 1. Wat heb je nodig

| Onderdeel | Type | Aantal | Link |
| --------- | ---- | ------ | ---- |
| Cilinderschroeven | M4x10mm (ISO4762/DIN912) | 12 | [Aliexpress](https://s.click.aliexpress.com/e/_c4WUfT79) · [Amazon.de](https://amzn.to/49r8kCE) |
| Cilinderschroeven | M2x6mm (ISO4762/DIN912) | 6 | [Aliexpress](https://s.click.aliexpress.com/e/_c4WUfT79) · [Amazon.de](https://amzn.to/4u4l5du) |
| M4 Heat Inserts ⚠️ | 6,3mm OD (6mm past ook), max. 9mm lang | 12 | [Aliexpress](https://s.click.aliexpress.com/e/_c3iaYfkD) · [Amazon.de](https://amzn.to/4wZr2uZ) |

⚠️ Heat inserts: **alleen voor de heat insert-versie**.

| Gereedschap | Waarvoor | Link |
| ----------- | -------- | ---- |
| Inbussleutelset | M4- en M2-schroeven | [Aliexpress](https://s.click.aliexpress.com/e/_c3OuwTrf) · [Amazon.de](https://amzn.to/4nWmdhU) |
| Tang / Zijkniptang | Cameraframes verkleinen | [Aliexpress](https://s.click.aliexpress.com/e/_c4NYxuoH) · [Amazon.de](https://amzn.to/3PBMeql) |
| Soldeerbout | Heat inserts (alleen heat insert-versie) | [Aliexpress](https://s.click.aliexpress.com/e/_c3Jtjkzn) · [Amazon.de](https://link.amazon/B0cF42QVw) |

> - 🖨️ Gebruik je de Makerworld .3mf-profielen niet? Zie de **[Printgids](PRINTING.md)**.
> - 🧩 Extra onderdelen (bijv. een gesloten schroefdeksel voor arm-uiteinden zonder kabel): **[Alternative Files](Alternative%20Files/README.md)**.
> - 💸 Sommige links zijn affiliate links - ze steunen het project zonder extra kosten voor jou.

---

## 2. Camera-armen

Bouw **3 armen**. Dit is voor elke ringoptie hetzelfde.

**① Camera verkleinen** - breek de geperforeerde framerand af met een tang (38 → 32 mm). Alleen nodig als je camera het grotere frame heeft.

<a href="images/03_general/01_camera_resize.png"><img src="images/03_general/01_camera_resize.png" width="600" alt="camera verkleinen"></a>

**② Heat inserts** - smelt de M4-inserts in de arm en de kop. *Self-tapping-versie: sla deze stap over.*

<a href="images/03_general/02_heat_inserts.png"><img src="images/03_general/02_heat_inserts.png" width="600" alt="heat inserts"></a>

**③ Kop + arm** - **2× M4**. Trek de USB-kabel door het interne kanaal en sluit hem aan op de 4-pins connector van de camera.

<a href="images/03_general/03_arm_assembly.png"><img src="images/03_general/03_arm_assembly.png" width="400" alt="kop en arm"></a>

**④ Camera + zonnekap** - zet de camera-PCB vast met **2× M2** (self-tapping, twee is bewust genoeg). Draai de zonnekap met de klok mee in het deksel en klik het deksel op de kop. *Het printprofiel bevat twee zonnekap-ontwerpen - kies er één.*

<a href="images/03_general/04_lens_hood.png"><img src="images/03_general/04_lens_hood.png" width="600" alt="zonnekap"></a>

**Resultaat: 3 complete armen**

[<img src="images/03_general/05_result_phase1.png" width="200" alt="volledig gemonteerde camera-armen">](images/03_general/05_result_phase1.png)

---

## 3. Kies je ring

<table>
  <tr>
    <td align="center"><a href="#winmau-plasma"><img src="images/00_thumbnails/plasma.jpg" width="240" alt="Winmau Plasma"><br><b>Winmau Plasma</b></a></td>
    <td align="center"><a href="#it2-diy-ring"><img src="images/00_thumbnails/diy.jpg" width="240" alt="IT2 DIY-ring"><br><b>IT2 DIY-ring</b></a></td>
    <td align="center"><a href="#target-corona"><img src="images/00_thumbnails/corona.jpg" width="240" alt="Target Corona"><br><b>Target Corona</b></a></td>
    <td align="center"><a href="#low-ceiling-diy-ring"><img src="images/00_thumbnails/low_ceiling.jpg" width="240" alt="Low Ceiling DIY-ring"><br><b>Low Ceiling DIY</b></a></td>
  </tr>
</table>

### Winmau Plasma

**①** Schroef de 3 armen met elk **2× M4**-schroeven op de Plasma-ring.

<a href="images/04_options/01_plasma_mounting.png"><img src="images/04_options/01_plasma_mounting.png" width="600" alt="Plasma montage"></a>

### IT2 DIY-ring

**①** Verbind de ringsegmenten (zwaluwstaarten). Zorg dat ze stevig vastzitten.

<a href="images/04_options/02_diy_ring_assembly.png"><img src="images/04_options/02_diy_ring_assembly.png" width="600" alt="ring monteren"></a>

**②** Druk de LED-strip in het kanaal. **Begin onderaan**, zodat de stroomkabel daar uitkomt.

<a href="images/04_options/03_diy_led_install.png"><img src="images/04_options/03_diy_led_install.png" width="600" alt="LED-strip plaatsen"></a>

**③** Schroef de 3 armen met elk **2× M4**-schroeven op de ring.

<a href="images/04_options/04_diy_arm_mounting.png"><img src="images/04_options/04_diy_arm_mounting.png" width="600" alt="armen monteren"></a>

**④** Steek de draadeinden van de LED-strip in de **DC-aansluiting**: rood in **+**, zwart in **−**. Sluit daarna de **12V-voeding** aan (zie [Elektronica](#7-elektronica--faq)).

### Target Corona

**①** Schroef de **onderste adapterdelen** met **2× M4**-schroeven per arm op de 3 armen.

<a href="images/04_options/05_corona_adapter_prep.png"><img src="images/04_options/05_corona_adapter_prep.png" width="600" alt="Corona adapter voorbereiden"></a>

**②** Leg de Corona-ring in de uitsparingen van de adapters.

<a href="images/04_options/06_corona_ring_mounting.png"><img src="images/04_options/06_corona_ring_mounting.png" width="600" alt="Corona ring plaatsen"></a>

**③** Haak de **bovenste adapterdelen** in de ring en klik ze vast.

<a href="images/04_options/07_corona_adapter_hook.png"><img src="images/04_options/07_corona_adapter_hook.png" width="600" alt="adapter vastklikken"></a>

**④** Verdeel de armen op ongeveer **120°** van elkaar - dat scheelt later fijnafstelling.

<a href="images/04_options/08_corona_alignment.png"><img src="images/04_options/08_corona_alignment.png" width="600" alt="Corona uitlijning"></a>

### Low Ceiling DIY-ring

Voor plafonds vanaf **2,00 m**. Bouw hem zoals de [IT2 DIY-ring](#it2-diy-ring).

> ⚠️ Deze ring heeft **6 verschillende segmenttypen** - de 3 armsegmenten verschillen van de standaardring (twee zijn gespiegeld en korter). **Leg alle stukken eerst in de juiste volgorde neer** - verbonden zwaluwstaarten krijg je moeilijk weer los.

<a href="images/04_options/09_low_ceiling_assembly.png"><img src="images/04_options/09_low_ceiling_assembly.png" width="600" alt="Low Ceiling ring"></a>

---

## 4. Camera-oriëntatie

Richt één arm op het **11**- of **6**-segment ([Autodarts-richtlijnen](https://autodarts.diy/getting-started/camera-positioning/)). **Low Ceiling** of **draagbare standaard:** gebruik het **3**-segment.

<a href="images/01_overview/camera_positions.png"><img src="images/01_overview/camera_positions.png" width="800" alt="camera posities"></a>

---

## 5. Wandmontage

| | **Direct aan de muur** | **[IT2 Baseplate](BASEPLATE.nl.md)** |
| - | - | - |
| Gaten | 6 voor de armen + 2 voor de dartbordophanging | 3 |
| Uitlijning | Boorsjabloon of meten | Ingebouwd |
| Extra's | Minste onderdelen, zit vlak tegen de muur | Geluidsdemping, geschikt voor dartbordstandaard |

Met Baseplate? → **[Baseplate Handleiding](BASEPLATE.nl.md)**. Direct monteren? Lees verder.

### Optie 1: Boorsjabloon (aanbevolen)

1. Centreer het sjabloon op de bullseye-hoogte (**1,73 m**).
2. Zet het waterpas.
3. Markeer de gaten. **Twee diagonale gaten per arm** zijn genoeg.

> 💡 Hoofdarm aan de andere kant? Draai het sjabloon ondersteboven en zet het waterpas op de onderrand.

<a href="images/01_overview/drill_template.png"><img src="images/01_overview/drill_template.png" width="600" alt="boorsjabloon"></a>

### Optie 2: Meten en aftekenen

<a href="images/01_overview/manual_marking.png"><img src="images/01_overview/manual_marking.png" width="600" alt="handmatig aftekenen"></a>

---

## 6. Tips

- Draai schroeven alleen **handvast** aan - te vast aandraaien belast de heat inserts.
- **Self-tapping-versie:** plastic schroefdraad strip makkelijk, en dat is **niet te herstellen**.

---

## 7. Elektronica & FAQ

<details>
<summary><b>Aanbevolen elektronica</b></summary>

| Onderdeel | Type | Link | Opmerking |
| --------- | ---- | ---- | --------- |
| Camera's | HBV OV2710 | [Aliexpress](https://s.click.aliexpress.com/e/_c4bziy33) | Beste prijs-kwaliteitverhouding |
| LED-strip | Auxmer 5000K 12V 9.6W | [Aliexpress](https://s.click.aliexpress.com/e/_c3z7FC4l) | Beste kleurweergave |
| Voeding | 12V 3A | [Aliexpress](https://s.click.aliexpress.com/e/_c2IYxq1R) | Voor de DIY LED-strip |
| DC-connector | 2,1mm DC-bus | [Aliexpress](https://s.click.aliexpress.com/e/_c3L2uy4H) | Voeding → LED's |
| PC | Dell Wyse 5070 (≥4GB RAM, ≥16GB opslag) | [eBay](https://www.ebay.de/sch/i.html?_nkw=dell+wyse+5070) | Goede prijs-kwaliteitverhouding |
| Touchscreen | Anmite 16" | [Aliexpress](https://s.click.aliexpress.com/e/_c34qKHYZ) | Goede prijs-kwaliteitverhouding |

</details>

<details>
<summary><b>Welke camera's?</b></summary>

De **HBV OV2710**. Autodarts is beperkt in resolutie, dus duurdere camera's helpen niet. De goedkopere OV9732 heeft veel betere verlichting nodig.

</details>

<details>
<summary><b>Welke LED-strip?</b></summary>

Vermijd USB-strips. Budget: een 6000K COB-strip (12V of 24V). Beste keuze: **Auxmer 5000K, 120 LED's/m (9.6W, CRI90)** - in mijn tests zelfs beter dan de Winmau Plasma.

</details>

<details>
<summary><b>Raspberry Pi of Mini-PC?</b></summary>

Tenzij je al een Pi hebt, neem een refurbished Mini-PC - vaak goedkoper (vanaf €50), sneller en beter met touchscreens. Mijn favoriet: **Dell Wyse 5070** (4GB RAM, 16GB opslag).

</details>

---

## 8. Licentie

IT2 valt onder een eigen licentie voor commercieel gebruik, privé delen en community-ondersteuning - zie **[LICENSE.md](LICENSE.md)**.
