# Smart Short Shifter – Gear Position Sensing (POC)

Proof-of-concept för ett **OEM+ short shifter-system med elektronisk växelpositionsdetektering**, avsett för BMW E30 / E36 / E46 (med fokus på ZF 5-växlad låda som startpunkt).

Projektet syftar till att kombinera **mekanisk precision** med **robust, dold elektronik** som kan avgöra aktuell växel utan att påverka växelkänsla eller kräva ingrepp i bilens interiör.

---

## 🎯 Mål med POC
- Detektera växelposition (R, N, 1–6) via **magnet + hallgivare**
- Bygga ett **rent 3.3 V-system** (ingen 5 V-domän)
- Använda **STM32** som framtida produkt-MCU
- Möjliggöra **CAN-output** (t.ex. för E46 M3 SMG → manuell konvertering)
- Hålla lösningen **helt dold under spakbooten**

POC körs initialt på bänk.

---

## 🧠 Systemkoncept (översikt)

- **1 permanent magnet** monterad på rörlig del av shifter-mekaniken
- **4 st linjära analoga hallgivare** placerade i kvadrat runt magneten
- Magnetens relativa position ger fyra analoga värden
- MCU beräknar X/Y-position och klassificerar växel via zoner + hysteresis
- Resultat skickas via UART/CAN

Reverse (R) ligger **uppe till vänster**, följt av klassiskt H-mönster (1–5/6).

---

## 🔧 Hårdvara (POC)

### MCU
- **STM32F103C8T6**
  - 72 MHz Cortex-M3
  - 2× 12-bit ADC
  - Inbyggd CAN-kontroller
  - Vald för låg kostnad, stor tillgänglighet och enkel framtida PCB-integration

### Hallgivare
- **4× Allegro ALS31001LUAA**
  - Linjär analog Hall-sensor
  - 3.3 V drift (direkt kompatibel med STM32 ADC)
  - Through-hole (SIP-3) → enkel POC-montering
  - Typisk ström: ~5.5 mA per sensor

### CAN-transceiver
- **SN65HVD230**
  - 3.3 V CAN-transceiver
  - ISO 11898-2 kompatibel
  - Direktkoppling mot STM32 bxCAN
  - Låg komplexitet, mycket beprövad

### Spänningsreglering
- **LMR16006 (buck-regulator)**
  - Input: upp till 40 V (anpassad för 12–16 V fordon)
  - Output: 3.3 V
  - Max 600 mA (god marginal)
  - Driver MCU, hallgivare, CAN och debug-LEDs

---

## ⚡ Strömbudget (översikt)

| Del | Ström (max) |
|---|---|
| 4× ALS31001 | ~22 mA |
| STM32F103 | <100 mA (realistiskt) |
| SN65HVD230 | upp till ~75 mA (dominant) |
| LEDs / övrigt | ~10–30 mA |
| **Total** | ~150–250 mA |

→ Gott om marginal till LMR16006 (600 mA).

---

## 🔌 Signalkedja

1. Läs 4 ADC-kanaler (hallgivare)
2. Subtrahera offset (kalibrerad neutral)
3. Beräkna:

X = (TR + BR) − (TL + BL)
Y = (TL + TR) − (BL + BR)

4. Normalisera (valfritt)
5. Klassificera växel via zoner + hysteresis
6. Publicera växel via UART / CAN

---

## 🔄 Kommunikation

### POC
- UART (debug / logging)
- CAN (egen ID, enkel gear-enum)

### Framtid
- E46 M3 SMG-cluster-integration via CAN
- Data till ECU / dash / logger

---

## 🧪 Status
- [x] Systemarkitektur beslutad
- [x] Sensorval fastslaget (3.3 V)
- [x] Regulator + CAN-transceiver valda
- [ ] Bänk-POC (ADC + klassificering)
- [ ] Mekanisk jig för magnet/sensor
- [ ] Första PCB-revision
- [ ] Fordonstest (E36 ZF 5v)

---

## 🚗 Målplattformar
- BMW E30
- BMW E36 (ZF 5-växlad)
- BMW E46
- Särskilt fokus: **E46 M3 SMG → manuell konvertering**

---

## 📌 Designprinciper
- OEM+ känsla
- Ingen synlig elektronik
- Ingen påverkan på växelkänsla
- Robust mot vibration, temperatur och toleranser
- Skalbär mot serieproduktion

---

## 📄 Licens
TBD (privat utvecklingsprojekt / kommersiellt förarbete)

---

## ✍️ Notering
Detta repository är ett **tekniskt POC** och representerar inte slutlig produktdesign. All kod och hårdvara är under aktiv utveckling.
