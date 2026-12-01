# CalcMitra verification — 1 December 2026

Working preview: https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html

All 20 homepage calculator links rendered successfully on the live preview. Formula units and assumptions are displayed on every calculator, in English/Hindi labels. The multi-page repository uses the same app.js engine as the preview; its individual .html pages have unique static SEO titles/descriptions and local shared assets.

## Formula and known-value checks

### Room airflow calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#airflow-cfm) · [Source page](airflow-cfm.html)

Formula: CFM = volume(ft³) × ACH / 60; m³/h = CFM × 1.6990108

**PASS:** 10 × 10 × 10 ft, ACH 6: 1000 × 6/60 = 100 CFM; 169.9011 m³/h.

### Duct size calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#duct-size) · [Source page](duct-size.html)

Formula: A(ft²) = CFM / velocity(fpm); D = √(4A/π); W = √(A×ratio); H = √(A/ratio)

**PASS:** 1000 CFM / 800 fpm = 1.25 ft² = 0.1161288 m²; √(4A/π) = 384.5254 mm. Rectangles round UP to 25 mm.

### Cooling load estimate

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#cooling-load) · [Source page](cooling-load.html)

Formula: BTU/h = area(ft²) × 20 × factor + people × 600 + appliance W × 3.412142; TR = BTU/h / 12000

**PASS:** 12 × 12 ft, factor 1.2, 2 people, 200 W: 144×20×1.2+1200+682.4283=5338.4283 BTU/h; 0.4449 TR. Rough estimate only.

### Fan laws & pulley calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#fan-laws) · [Source page](fan-laws.html)

Formula: r=N₂/N₁; Q₂=Q₁r; P₂=P₁r²; W₂=W₁r³; fan RPM=motor RPM × motor pulley / fan pulley

**PASS:** 1000→1200 RPM gives ratio 1.2: 1000 CFM→1200, 100 Pa→144, 1 kW→1.728. Pulley mode: 1440×100/200=720 RPM.

### Motor RPM calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#motor-rpm) · [Source page](motor-rpm.html)

Formula: Synchronous RPM=120 × frequency(Hz) / poles; actual RPM=synchronous RPM × (1−slip/100)

**PASS:** 50 Hz, 4 poles: 120×50/4=1500 RPM; 3% slip gives 1455 RPM; 4% gives 1440; 5% gives 1425.

### Motor current calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#motor-current) · [Source page](motor-current.html)

Formula: 3φ: I=shaft kW × 1000/(√3 × V × PF × η); 1φ: omit √3; 1 HP=0.745699872 kW

**PASS:** 3-phase 10 kW, 400 V, PF .85, efficiency .90: 10000/(√3×400×.85×.90)=18.8677 A.

### Electrical power calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#power-calculator) · [Source page](power-calculator.html)

Formula: kVA=V × I × phase factor / 1000; kW=kVA × PF; equivalent HP=kW / 0.745699872; factor=√3 (3φ), 1 (1φ)

**PASS:** 3-phase 400 V, 10 A, PF 1: √3×400×10/1000=6.9282 kVA and kW; 9.2909 equivalent HP.

### Power factor correction

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#pf-correction) · [Source page](pf-correction.html)

Formula: Capacitor kVAR=kW × [tan(acos(PF₁))−tan(acos(PF₂))]

**PASS:** 100 kW, PF .8→.95: 100×(.75−.3286841)=42.1316 kVAR.

### Voltage drop calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#voltage-drop) · [Source page](voltage-drop.html)

Formula: ΔV=factor × I × R(Ω/km) × one-way m / 1000; factor=2 (1φ), √3 (3φ); %=100 × ΔV / supply V

**PASS:** 1-phase 20 A, 50 m one-way, 2.5 mm² Cu at typical 7.41 Ω/km, 230 V: 2×20×7.41×50/1000=14.82 V; 6.4435%, fails indicative 5%.

### Electricity cost calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#electricity-cost) · [Source page](electricity-cost.html)

Formula: Daily kWh=W/1000 × hours; daily ₹=kWh × tariff; monthly ₹=daily ₹ × days

**PASS:** 1000 W×8h/1000=8 kWh/day; at ₹8/unit gives ₹64/day and ₹1920 for 30 days.

### Ohm’s law calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#ohms-law) · [Source page](ohms-law.html)

Formula: V=I × R; I=V/R; R=V/I; P=V × I

**PASS:** 12 V / 2 A = 6 Ω, P=24 W. Also 24 V / 4 Ω = 6 A, P=144 W. Zero resistance rejected.

### Resistor colour code

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#resistor-color-code) · [Source page](resistor-color-code.html)

Formula: 4 bands: (10a+b) × 10ᵐ Ω; 5 bands: (100a+10b+c) × 10ᵐ Ω; range=value × (1±tolerance/100)

**PASS:** 4-band brown-black-red-gold: 10×100=1000 Ω ±5% (950–1050 Ω). 5-band brown-black-black-red-gold: 100×100=10000 Ω ±5%.

### Battery backup calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#battery-backup) · [Source page](battery-backup.html)

Formula: Runtime h=bank V × bank Ah × inverter efficiency × usable discharge fraction / load W

**PASS:** 24 V×100 Ah×.9 inverter×.5 usable /400 W=2.7 h; usable energy1080 Wh.

### DG size guidance

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#dg-sizing) · [Source page](dg-sizing.html)

Formula: Demand kW=connected kW × demand factor; required kVA=demand kW/PF × (1+spare%/100); round UP to listed rating

**PASS:** 100 kW×.8 demand /.8 PF×1.25 spare=125 kVA, rounds up to listed125 kVA rating. Guidance only; motor starting is excluded.

### CFM from measured velocity

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#cfm-from-velocity) · [Source page](cfm-from-velocity.html)

Formula: CFM=average velocity(fpm) × effective area(ft²); rectangle A=W×H; round A=πD²/4; effective A=A×free%; m³/h=CFM×1.6990108

**PASS:** 24×12in=2ft²; 500fpm×2=1000 CFM,1699.0108 m³/h. Round12in at500fpm:392.6991 CFM. Known2ft² at50% free:500 CFM. 2.54m/s at2ft²:1000 CFM.

### Sensible heat calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#sensible-heat) · [Source page](sensible-heat.html)

Formula: Q(BTU/h)=1.08 × CFM × Δ°F; kW=BTU/h / 3412.141633; SI equivalent: kW≈1.207 × flow(m³/s) × Δ°C

**PASS:** 1000 CFM×20°F×1.08=21600 BTU/h; /3412.141633=6.3303 kW. A temperature difference uses no +32 offset.

### Dew point calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#dew-point) · [Source page](dew-point.html)

Formula: γ=ln(RH/100)+17.62T/(243.12+T); dew point °C=243.12γ/(17.62−γ); T in °C

**PASS:** Magnus at30°C,60%RH: γ=ln(.6)+17.62×30/(243.12+30); dew point21.3854°C. At100%RH, dew point30°C. RH0 rejected.

### Pump power calculator

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#pump-power) · [Source page](pump-power.html)

Formula: Hydraulic kW=ρ × g × flow(m³/s) × head(m)/1000; ρ=1000 kg/m³; g=9.80665; shaft kW=hydraulic kW/η; HP=kW/0.745699872

**PASS:** 10m³/h at20m: 1000×9.80665×(10/3600)×20/1000=.5448139 kW hydraulic; /.7=.7783056 kW shaft;1.0437 HP.

### Pipe water velocity

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#pipe-velocity) · [Source page](pipe-velocity.html)

Formula: Velocity(m/s)=flow(m³/s) / [π × inner diameter(m)²/4]

**PASS:** 10m³/h through50mm inner diameter: (10/3600)/(π×.05²/4)=1.4147m/s.

### Engineering unit converter

[Preview](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html#unit-converter) · [Source page](unit-converter.html)

Formula: Output=input × source factor / target factor. Temperature uses offsets: K=°C+273.15; °C=(°F−32)×5/9.

**PASS:** 1TR=12000 BTU/h;100CFM=169.9011m³/h;1mmWC=9.80665Pa;0°C=32°F;1ft=.3048m;1ft²=.09290304m²;1000L=1m³;100fpm=.508m/s;1kWh=3600kJ.

## Language, responsiveness and privacy checks

- Phone viewport 390×844 preview: RPM labels and results switched to Hindi; four-percent slip produced1440 RPM. No layout overflow or script errors reported.
- Hindi results verified on motor-current, airflow and electricity-cost. Closing/reopening the live page preserved Hindi using cm-lang.
- Live desktop calculation update measured0.9ms for a slip change; resource count stayed1 before/after. One normal live page navigation took about2.55s in this browser, compressed transfer19714bytes. This is not a cheap-Android, offline or throttled-network benchmark.
- Authored app.js is about45KB UTF-8; CSS about2.7KB. No packages, models, external libraries, fonts, fetch/XHR or input uploads in authored code. No forms or backend. Only cm-lang language preference is persistent; inputs stay in memory.
- The boba.page hosting layer injects a Cloudflare Insights beacon. It is not a dependency of any calculator and is absent from repository source. Therefore the hosted preview is not claimed to make zero third-party requests. Hosting receives ordinary HTTP/IP logs.

## Engineering limitations

- Any arbitrary two of V,I,PF cannot determine electrical power: V and I are required, with PF explicitly defaulted to1. The UI explains this instead of fabricating an answer.
- Cooling load and DG recommendations are rules-of-thumb, not design calculations. Voltage drop uses approximate20°C DC copper resistance, omits reactance/PF/temperature corrections; the5% check is indicative, not code certification.
- Battery runtime, fan affinity, duct/pump sizing and dew-point approximation assumptions are shown on the pages. Critical field/design decisions need a qualified professional.
- Preview uses hash routes for all20 tools because the publishing service limits the number of files. The GitHub repository has separate actual .html pages.
- Netlify production deployment is deferred; no site/subdomain or auto-deploy integration is claimed active. sitemap.txt uses the preferred planned hostname and must be updated if the eventual hostname differs.
