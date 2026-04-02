# Prototype: The GrowPod

## Design Specifications

### Physical Specifications

| Parameter | Specification |
|-----------|--------------|
| Base unit | Modified 20ft ISO shipping container (6.1m x 2.44m x 2.59m) |
| Weight (loaded) | 4,200 kg |
| External finish | High-albedo white ceramic coating (solar reflectance index > 0.85) |
| Insulation | 100mm closed-cell spray foam (R-30) |
| Internal growing area | 28 m2 vertical growing surface across 8 aeroponic towers |
| Door | Double-sealed airlock entry to maintain climate control |
| Foundation | Adjustable steel levelling legs; no concrete pad required |

### Aeroponic System

| Parameter | Specification |
|-----------|--------------|
| Tower type | Vertical aeroponic columns, 2.2m height, 44 plant sites each |
| Total plant sites | 352 per GrowPod |
| Misting cycle | 5 seconds on / 3 minutes off (adjustable via controller) |
| Nutrient delivery | Closed-loop recirculating; 500L primary tank + 200L reserve |
| Water consumption | 12-15 litres/day (vs. 300+ litres for equivalent soil farming) |
| Grow lighting | Full-spectrum LED bars, 400 umol/m2/s PPFD, 16hr photoperiod |
| Crop cycle | Leafy greens: 21-28 days; Fruiting crops: 60-90 days |

### Energy System

| Parameter | Specification |
|-----------|--------------|
| Solar array | 12 x 420W monocrystalline panels (5.04 kW peak) |
| Mounting | Roof-mounted tilt rack, adjustable 10-25 degrees |
| Battery storage | 20 kWh LiFePO4 (provides 36hr autonomy) |
| Inverter | 5kW hybrid inverter with MPPT charge controller |
| Daily consumption | ~12 kWh (lighting 7kWh, climate 3kWh, pumps 1.5kWh, controls 0.5kWh) |
| Backup | Manual hand-pump bypass for misting system |

### Climate Control

| Parameter | Specification |
|-----------|--------------|
| Target interior temp | 24C +/- 4C |
| Cooling | Dual evaporative cooling pads + DC exhaust fans |
| Humidity | 60-75% RH maintained via misting + evaporative system |
| Air filtration | HEPA + activated carbon intake filters (dust/sand protection) |
| External operating range | -5C to 55C ambient |

### Water System

| Parameter | Specification |
|-----------|--------------|
| Primary supply | Atmospheric water generator (AWG), 30L/day at 30% RH |
| Secondary supply | Manual fill port (tanker delivery or local well) |
| Storage | 500L food-grade HDPE tank (internal, insulated) |
| Filtration | 3-stage: sediment, activated carbon, UV sterilisation |
| pH/EC monitoring | Continuous inline sensors with auto-dosing |

### IoT and Control System

| Parameter | Specification |
|-----------|--------------|
| Controller | Raspberry Pi 4 + custom HAT with analog/digital I/O |
| Sensors | Temp, humidity, pH, EC, water level, light intensity, flow rate |
| Connectivity | 4G LTE modem + Iridium satellite backup |
| Data transmission | Hourly telemetry packets to central dashboard |
| Local interface | 7" touchscreen on interior wall (status, alerts, manual overrides) |
| Alerts | SMS + app notifications for Pod Keeper (critical thresholds) |

### Crop Portfolio (Optimised for Djibouti)

| Crop | Cycle | Yield/Pod/Month | Nutritional Focus |
|------|-------|-----------------|-------------------|
| Moringa | 30 days | 25 kg leaf | Protein, iron, vitamin A |
| Lettuce/spinach | 21 days | 40 kg | Folate, fibre, vitamin K |
| Cherry tomatoes | 75 days | 30 kg | Vitamin C, lycopene |
| Blueberries | 90 days (perennial) | 8 kg | Antioxidants, vitamin C |
| Basil/coriander | 25 days | 10 kg | Micronutrients, culinary value |
| Peppers | 70 days | 15 kg | Vitamin C, capsaicin |

**Total monthly output:** ~128 kg fresh produce per GrowPod

### Bill of Materials (Estimated Unit Cost)

| Component | Cost (USD) |
|-----------|-----------|
| Shipping container (modified) | $4,500 |
| Aeroponic towers + plumbing | $6,200 |
| LED grow lighting | $3,800 |
| Solar panels + mounting | $3,200 |
| Battery storage (LiFePO4) | $4,500 |
| Inverter + electrical | $1,800 |
| Climate control system | $2,200 |
| Atmospheric water generator | $3,500 |
| IoT/control system | $1,200 |
| Insulation + interior fit-out | $2,100 |
| Nutrient starter kit (6 months) | $800 |
| Shipping to Djibouti | $3,200 |
| Installation + commissioning | $2,000 |
| **Total per GrowPod** | **$39,000** |

### Prototype Timeline

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| Design finalisation | Weeks 1-4 | CAD drawings, BOM, procurement list |
| Container modification | Weeks 5-8 | Shell ready with insulation, airlock, electrical |
| Systems integration | Weeks 9-12 | Aeroponics, solar, climate, IoT installed |
| Factory testing | Weeks 13-14 | 2-week controlled environment test |
| Shipping to Djibouti | Weeks 15-18 | Sea freight to Djibouti port |
| Field installation | Weeks 19-20 | On-site setup at Ali Sabieh airstrip |
| Pod Keeper training | Weeks 19-22 | 2 local operators trained and certified |
| Monitored pilot | Weeks 21-34 | 14-week growing season with full telemetry |
| Evaluation report | Week 35 | Yield data, community impact, lessons learned |
