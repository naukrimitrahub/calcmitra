# CalcMitra

Practical engineering calculators by Kunal — BE Electrical Engineering, near Nagpur, India.

**[Try all20 calculators now](https://e7cgr7kcoeobe6vn.boba.page/N3W1M14DMIn8mtggpDnmdg/index.html)** · [Formulas and test results](TEST-RESULTS.md)

The temporary preview expires8 December2026 (09:01UTC /14:31IST) unless refreshed. It includes every calculator via hash links, English/Hindi switch, homepage and privacy.

## Simple, fast, private

Pure vanilla HTML/CSS/JavaScript. No npm, build, libraries, CDNs, models, fonts, APIs, accounts or server. Calculations run locally. Only language preference(cm-lang) is saved to localStorage. Calculator inputs are not uploaded or persisted. Hosting normally receives page requests/IP logs. The preview host injects a Cloudflare Insights beacon; the source here does not include it.

## Open or deploy (no coding required)

1. Keep every file in the same folder. Open index.html in a modern browser; calculations need JavaScript enabled. Each calculator has its own .html page.
2. For Netlify, after production deploys are available, import **naukrimitrahub/calcmitra**, branch **main**, leave build command empty, publish directory **.**. netlify.toml sets this directory. No package installation. Connect the repository for automatic deploys on future main-branch commits.
3. Request calcmitra.netlify.app if available; otherwise choose an alternative. **No Netlify site or subdomain has been reserved and no auto-deploy integration has been configured yet.** Update all URLs in sitemap.txt to the actual permanent hostname before submitting to search engines.

Netlify team kunalkolte24 reported production deploys paused on1 December2026. Per owner instruction, billing/plan changes and permanent deployment are deferred. A future free alternative is GitHub Pages from main/root; it has NOT been enabled. No existing repositories were edited.

## Tools

### HVAC
- [Room airflow calculator](airflow-cfm.html)
- [Duct size calculator](duct-size.html)
- [Cooling load estimate](cooling-load.html)
- [Fan laws & pulley calculator](fan-laws.html)
- [CFM from measured velocity](cfm-from-velocity.html)
- [Sensible heat calculator](sensible-heat.html)
- [Dew point calculator](dew-point.html)

### Electrical
- [Motor RPM calculator](motor-rpm.html)
- [Motor current calculator](motor-current.html)
- [Electrical power calculator](power-calculator.html)
- [Power factor correction](pf-correction.html)
- [Voltage drop calculator](voltage-drop.html)
- [Electricity cost calculator](electricity-cost.html)
- [Ohm’s law calculator](ohms-law.html)
- [Resistor colour code](resistor-color-code.html)
- [Battery backup calculator](battery-backup.html)
- [DG size guidance](dg-sizing.html)

### Mechanical
- [Pump power calculator](pump-power.html)
- [Pipe water velocity](pipe-velocity.html)

### Converters
- [Engineering unit converter](unit-converter.html)

## Updating later

Edit tool definitions, translations and calculations in app.js; shared appearance is in style.css. Each HTML page has a unique title and description. Add new pages to homepage tool definitions and sitemap.txt. Recheck known-value examples before publishing.

## Safety

Estimates are not design approval, code compliance or a substitute for a qualified engineer. See each tool assumptions. Cooling-load and DG sizing are guidance only. The power calculator needs V and I; PF defaults to1 because arbitrary two of V,I,PF do not mathematically determine power.
