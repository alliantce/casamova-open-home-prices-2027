# casamova Open Home Service Prices (2027)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Data Package: Frictionless v1](https://img.shields.io/badge/Data_Package-Frictionless_v1-blue.svg)](./datapackage.json)
[![Markets: PT · UK · IE · BR](https://img.shields.io/badge/Markets-PT_%C2%B7_UK_%C2%B7_IE_%C2%B7_BR-E31B54.svg)](https://casamova.com/api/public/prices/index.json)

Open, machine-readable benchmark pricing dataset covering **719 residential home improvement, repair, and maintenance scopes** across **Portugal (`pt-PT`, EUR)**, the **United Kingdom (`en-GB`, GBP)**, **Ireland (`en-IE`, EUR)**, and **Brasil (`pt-BR`, BRL)**.

Every figure in this repository is mirrored verbatim from the live **casamova Public Price API (`v1.0.0`)** on **21 December 2026** and published under **Creative Commons Attribution 4.0 International (`CC-BY-4.0`)** by **miMOTIVE Unipessoal, Lda.** (`casamova`).

> **Quote in 60 seconds.** / **Orçamento em 60 segundos.** — Structured homeowner scopes and quote-ready requests across local home-service professionals.

---

## Live API Endpoints & Repository Structure

| File / Endpoint | Format | Scopes | Currency | Live Canonical URL |
| :--- | :--- | :---: | :---: | :--- |
| `data/json/index.json` | JSON | Manifest | Multi | https://casamova.com/api/public/prices/index.json |
| `data/json/pt.json` · `data/csv/pt_home_service_prices_2027.csv` | JSON / CSV | 719 | EUR | https://casamova.com/api/public/prices/pt.json |
| `data/json/gb.json` · `data/csv/gb_home_service_prices_2027.csv` | JSON / CSV | 719 | GBP | https://casamova.com/api/public/prices/gb.json |
| `data/json/ie.json` · `data/csv/ie_home_service_prices_2027.csv` | JSON / CSV | 719 | EUR | https://casamova.com/api/public/prices/ie.json |
| `data/json/br.json` · `data/csv/br_home_service_prices_2027.csv` | JSON / CSV | 719 | BRL | https://casamova.com/api/public/prices/br.json |

- **Frictionless Data Package descriptor:** [`datapackage.json`](./datapackage.json)
- **Citation metadata (GitHub native Cite button):** [`CITATION.cff`](./CITATION.cff)
- **Open licence:** [`LICENSE`](./LICENSE) (`CC-BY-4.0`)

### CSV Schema (`data/csv/*_home_service_prices_2027.csv`)

```text
market,locale,currency,category,service_slug,service_name,unit,min_price,typical_price,max_price,license,source_api_url,snapshot_date
```

---

## 1. Portugal (`pt-PT`, EUR) — Lisboa, Porto & Margem Sul

Valores indicativos de mercado em Portugal (EUR) para obras, reparações e manutenção residencial, espelhados diretamente da API pública da `casamova` (`pt.json`, 719 serviços). **Orçamento em 60 segundos.**

| Código | Serviço (`pt-PT`) | Referência | Mínimo | Típico | Máximo |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `VAL-HV-BOIL-INS-01` | Fornecimento e instalação de caldeira nova com chaminé e controlos | 1 unidade | €1,620 | **€2,470** | €3,770 |
| `VAL-HV-BOIL-MNT-01` | Manutenção anual de caldeira | 1 visita | €60 | **€85** | €120 |
| `VAL-HV-HEAT-INS-01` | Fornecimento e instalação de bomba de calor ar-água (aquecimento e AQS) | 1 sistema | €5,180 | **€8,020** | €12,400 |
| `VAL-HV-AIR-INS-01` | Fornecimento e instalação de ar condicionado monosplit 9000 BTU | 1 unidade | €660 | **€910** | €1,250 |
| `VAL-PL-EMER-RST-01` | Canalizador de urgência (fora de horas): 2 horas para rotura ou fuga grave | 1 intervenção | €110 | **€160** | €230 |
| `VAL-PL-BATH-INS-01` | Fornecimento e instalação de base de duche, misturadora e resguardo | 1 conjunto | €590 | **€880** | €1,300 |
| `VAL-EL-ELFA-DIA-02` | Eletricista de urgência (fora de horas): primeira hora para colocar em segurança | 1 hora | €55 | **€80** | €120 |
| `VAL-RF-FLAT-RPL-01` | Substituição de impermeabilização de cobertura plana (referência 30 m²) | 30 m² | €1,820 | **€2,740** | €4,130 |
| `VAL-SE-SOLA-INS-03` | Fornecimento e instalação de painéis solares sem bateria (referência 4 kWp) | 4 kWp | €3,250 | **€5,030** | €7,770 |
| `VAL-RN-BARE-PRC-01` | Remodelação completa de casa de banho (~6 m²) | 1 divisão | €5,400 | **€7,470** | €10,300 |

**Páginas locais de referência em Portugal (`casamova`):**
- [Guia de preços em Portugal](https://casamova.com/pt/pt/prices?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-pt-prices)
- [Canalizadores em Lisboa](https://casamova.com/pt/pt/lisboa/plumbing?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-pt-lisboa-plumbing) · [Eletricistas em Lisboa](https://casamova.com/pt/pt/lisboa/lisboa/electrical?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-pt-lisboa-electrical)
- [Eletricistas no Porto](https://casamova.com/pt/pt/porto/electrical?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-pt-porto-electrical) · [Climatização e bombas de calor no Porto](https://casamova.com/pt/pt/porto/hvac-heat-pumps?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-pt-porto-hvac)
- [Canalizadores em Almada (Margem Sul)](https://casamova.com/pt/pt/setubal/almada/plumbing?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-pt-almada-plumbing) · [Janelas e portas no Seixal (Margem Sul)](https://casamova.com/pt/pt/setubal/seixal/windows-doors?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-pt-seixal-windows)

---

## 2. United Kingdom (`en-GB`, GBP) — London

Indicative UK residential benchmark prices (GBP), mirrored verbatim from the live `casamova` Public Price API (`gb.json`, 719 scopes). **Quote in 60 seconds.**

| Code | Service Scope (`en-GB`) | Reference | Min | Typical | Max |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `VAL-HV-BOIL-INS-01` | Supply and install a new boiler with flue and controls | 1 unit | £1,990 | **£3,140** | £4,960 |
| `VAL-HV-BOIL-MNT-01` | Annual boiler service | 1 visit | £90 | **£140** | £220 |
| `VAL-HV-HEAT-INS-01` | Supply and install an air-to-water heat pump for heating and hot water | 1 system | £6,480 | **£10,200** | £16,200 |
| `VAL-HV-AIR-INS-01` | Supply and install 9000 BTU monosplit air conditioning | 1 unit | £820 | **£1,220** | £1,800 |
| `VAL-PL-EMER-RST-01` | Emergency plumber, out of hours: first two hours for a burst pipe or major leak | 1 call-out | £160 | **£250** | £400 |
| `VAL-PL-BATH-INS-01` | Supply and fit a shower: tray, mixer valve and screen | 1 set | £950 | **£1,500** | £2,370 |
| `VAL-EL-ELFA-DIA-02` | Emergency electrician, out of hours: first hour to make safe | 1 hour | £95 | **£140** | £220 |
| `VAL-RF-FLAT-RPL-01` | Replace a flat roof covering: strip and re-lay the membrane (30 m² reference) | 30 m² | £2,470 | **£3,810** | £5,860 |
| `VAL-SE-SOLA-INS-03` | Supply and install solar panels without a battery (4 kWp reference) | 4 kWp | £4,030 | **£6,360** | £10,000 |
| `VAL-RN-BARE-PRC-01` | Renovate approximately 6 m² bathroom | 1 room | £6,850 | **£10,000** | £14,600 |

**Local UK reference hubs (`casamova`):**
- [UK Home Improvement Price Guide](https://casamova.com/en/gb/prices?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-gb-prices)
- [Plumbers in London](https://casamova.com/en/gb/england/greater-london/london/plumbing?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-gb-london-plumbing) · [Electricians in London](https://casamova.com/en/gb/england/greater-london/london/electrical?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-gb-london-electrical)
- [HVAC & Heat Pumps in London](https://casamova.com/en/gb/england/greater-london/london/hvac-heat-pumps?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-gb-london-hvac) · [Roofing in London](https://casamova.com/en/gb/england/greater-london/london/roofing?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-gb-london-roofing) · [Solar Energy in London](https://casamova.com/en/gb/england/greater-london/london/solar-energy?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-gb-london-solar)

---

## 3. Ireland (`en-IE`, EUR) — Dublin

Indicative Irish residential benchmark prices (EUR), mirrored verbatim from the live `casamova` Public Price API (`ie.json`, 719 scopes). **Quote in 60 seconds.**

| Code | Service Scope (`en-IE`) | Reference | Min | Typical | Max |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `VAL-HV-BOIL-INS-01` | Supply and install a new boiler with flue and controls | 1 unit | €2,370 | **€3,730** | €5,870 |
| `VAL-HV-BOIL-MNT-01` | Annual boiler service | 1 visit | €110 | **€180** | €270 |
| `VAL-HV-HEAT-INS-01` | Supply and install an air-to-water heat pump for heating and hot water | 1 system | €7,590 | **€12,000** | €19,000 |
| `VAL-HV-AIR-INS-01` | Supply and install 9000 BTU monosplit air conditioning | 1 unit | €960 | **€1,420** | €2,100 |
| `VAL-PL-EMER-RST-01` | Emergency plumber, out of hours: first two hours for a burst pipe or major leak | 1 call-out | €200 | **€310** | €480 |
| `VAL-PL-BATH-INS-01` | Supply and fit a shower: tray, mixer valve and screen | 1 set | €1,130 | **€1,780** | €2,820 |
| `VAL-EL-ELFA-DIA-02` | Emergency electrician, out of hours: first hour to make safe | 1 hour | €110 | **€180** | €270 |
| `VAL-RF-FLAT-RPL-01` | Replace a flat roof covering: strip and re-lay the membrane (30 m² reference) | 30 m² | €3,210 | **€4,940** | €7,610 |
| `VAL-SE-SOLA-INS-03` | Supply and install solar panels without a battery (4 kWp reference) | 4 kWp | €4,790 | **€7,550** | €11,900 |
| `VAL-RN-BARE-PRC-01` | Renovate approximately 6 m² bathroom | 1 room | €8,750 | **€12,800** | €18,700 |

**Local Ireland reference hubs (`casamova`):**
- [Ireland Home Improvement Price Guide](https://casamova.com/en/ie/prices?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-ie-prices)
- [Plumbers in Dublin](https://casamova.com/en/ie/county-dublin/dublin/plumbing?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-ie-dublin-plumbing) · [Electricians in Dublin](https://casamova.com/en/ie/county-dublin/dublin/electrical?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-ie-dublin-electrical)
- [HVAC & Heat Pumps in Dublin](https://casamova.com/en/ie/county-dublin/dublin/hvac-heat-pumps?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-ie-dublin-hvac) · [Roofing in Dublin](https://casamova.com/en/ie/county-dublin/dublin/roofing?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-ie-dublin-roofing) · [Solar Energy in Dublin](https://casamova.com/en/ie/county-dublin/dublin/solar-energy?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-ie-dublin-solar)

---

## 4. Brasil (`pt-BR`, BRL) — Seção Independente

Referências de preços residenciais no Brasil (BRL) para reformas, manutenção e instalações, espelhadas diretamente da API pública da `casamova` (`br.json`, 719 serviços). Esta seção é mantida de forma independente do português europeu (`pt-PT`).

| Código | Serviço (`pt-BR`) | Referência | Mínimo | Típico | Máximo |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `VAL-HV-BOIL-INS-01` | Fornecimento e instalação de aquecedor/caldeira nova com duto e controles | 1 unidade | R$ 5,650 | **R$ 9,110** | R$ 14,700 |
| `VAL-HV-BOIL-MNT-01` | Revisão anual de aquecedor ou caldeira | 1 visita | R$ 140 | **R$ 210** | R$ 330 |
| `VAL-HV-HEAT-INS-01` | Fornecimento e instalação de bomba de calor ar-água (aquecimento e água quente) | 1 sistema | R$ 18,300 | **R$ 29,600** | R$ 47,900 |
| `VAL-HV-AIR-INS-01` | Fornecimento e instalação de ar-condicionado split 9000 BTU | 1 unidade | R$ 2,610 | **R$ 3,840** | R$ 5,640 |
| `VAL-PL-EMER-RST-01` | Encanador emergencial (fora do horário): 2 horas para vazamento grave | 1 atendimento | R$ 280 | **R$ 430** | R$ 670 |
| `VAL-PL-BATH-INS-01` | Fornecimento e instalação de box, base e misturador de chuveiro | 1 conjunto | R$ 2,610 | **R$ 4,230** | R$ 6,860 |
| `VAL-EL-ELFA-DIA-02` | Eletricista emergencial (fora do horário): primeira hora para tornar seguro | 1 hora | R$ 120 | **R$ 180** | R$ 280 |
| `VAL-RF-FLAT-RPL-01` | Troca de impermeabilização de laje ou cobertura plana (referência 30 m²) | 30 m² | R$ 5,360 | **R$ 8,370** | R$ 13,100 |
| `VAL-SE-SOLA-INS-03` | Fornecimento e instalação de painéis solares sem bateria (referência 4 kWp) | 4 kWp | R$ 11,600 | **R$ 18,800** | R$ 30,200 |
| `VAL-RN-BARE-PRC-01` | Reforma completa de banheiro (~6 m²) | 1 ambiente | R$ 16,500 | **R$ 24,300** | R$ 35,800 |

**Páginas locais de referência no Brasil (`casamova`):**
- [Guia de preços de serviços residenciais no Brasil](https://casamova.com/pt/br/prices?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-br-prices)
- [Profissionais em São Paulo](https://casamova.com/pt/br/sao-paulo?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-br-sp-hub) · [Encanadores em São Paulo](https://casamova.com/pt/br/sao-paulo/sao-paulo/plumbing?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-br-sp-plumbing) · [Eletricistas em São Paulo](https://casamova.com/pt/br/sao-paulo/sao-paulo/electrical?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-br-sp-electrical)
- [Encanadores no Rio de Janeiro](https://casamova.com/pt/br/rio-de-janeiro/rio-de-janeiro/plumbing?utm_source=github&utm_medium=open_data&utm_campaign=open_home_prices_2027&utm_content=gh52-br-rj-plumbing)

---

## How to Cite (`CC-BY-4.0`)

You are free to share, adapt, and build upon this dataset for editorial, research, or commercial work, provided you give appropriate attribution to `casamova` under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

### Markdown
```markdown
Source: [casamova Open Home Service Prices (2027)](https://casamova.com/en/gb/prices) (CC-BY-4.0, snapshot 2026-12-21).
```

### HTML
```html
Source: <a href="https://casamova.com/en/gb/prices">casamova Open Home Service Prices (2027)</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC-BY-4.0</a>, snapshot 2026-12-21).
```

### BibTeX
```bibtex
@dataset{casamova_open_home_prices_2027,
  author       = {{casamova (miMOTIVE Unipessoal, Lda.)}},
  title        = {{casamova Open Home Service Prices (2027)}},
  year         = {2026},
  month        = dec,
  version      = {1.0.0},
  publisher    = {miMOTIVE Unipessoal, Lda.},
  url          = {https://casamova.com/api/public/prices/index.json},
  license      = {CC-BY-4.0}
}
```

---

## Publisher & Official Entity Anchors

- **Publisher:** `casamova` — miMOTIVE Unipessoal, Lda. (Almada, Portugal · NIF `PT513190686`)
- **Price Guides:** [Portugal (`pt-PT`)](https://casamova.com/pt/pt/prices) · [United Kingdom (`en-GB`)](https://casamova.com/en/gb/prices) · [Ireland (`en-IE`)](https://casamova.com/en/ie/prices) · [Brasil (`pt-BR`)](https://casamova.com/pt/br/prices)
- **Official Profiles (`sameAs`):**
  - LinkedIn: https://www.linkedin.com/company/casamova/
  - Reddit: https://www.reddit.com/user/casamovacom
  - Racius (Portugal registry): https://www.racius.com/mimotive-conteudos-digitais-unipessoal-lda/
  - TikTok: https://www.tiktok.com/@casamova
  - Facebook: https://www.facebook.com/profile.php?id=1438964872629728
  - Instagram: https://www.instagram.com/casamovacom/
  - Pinterest: https://www.pinterest.com/casamova/
