# Way En Ciel – zone data

Low-emission, zero-emission and road-charging zone data used by the Way En Ciel
app, updated automatically from official open data. Each zone records its
source, licence, last-verified date, confidence and data-quality notes.

- `manifest.v2.json` – version, sha256, size (small; poll this)
- `zones.v2.json` – the dataset ([schema v2](zone-dataset.schema.json))
- `report.md` – what changed in the latest release
- `manifest.json` / `zones.json` – frozen schema v1 files, kept for old app builds

**Road signs always take precedence.** This data may be incomplete or out of date.

## Licence and attribution

This dataset is made available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

It contains information from:

- **France** – Base nationale consolidée des Zones à Faibles Émissions,
  transport.data.gouv.fr, licence ODbL 1.0
- **Paris** – Zone à faibles émissions, Ville de Paris, licence ODbL 1.0
- **Grand Paris, Grenoble (cars)** – perimeters derived from IGN BD TOPO (2026) and
  Grenoble-Alpes Métropole data, Licence Ouverte 2.0 (Etalab)
- **Germany** – Umweltzonen in Deutschland, © Umweltbundesamt (UBA),
  Datenlizenz Deutschland – Namensnennung – Version 2.0 (https://www.govdata.de/dl-de/by-2-0).
  Zone status and sticker rules checked against the UBA overview at https://gis.uba.de/website/umweltzonen/
- **Netherlands** – Emissiezones, Nationaal Dataportaal Wegverkeer (NDW), CC0 1.0
- **United Kingdom (London)** – ULEZ and Congestion Charge boundaries, Transport for London /
  Greater London Authority. Contains public sector information licensed under the
  Open Government Licence v2.0. Charges and hours checked against tfl.gov.uk.
- **Belgium** – LEZ Bruxelles: © Bruxelles Environnement, CC BY 4.0;
  LEZ Gent: © Stad Gent, Modellicentie Gratis Hergebruik;
  LEZ Antwerpen: © OpenStreetMap contributors, ODbL 1.0.
  Access rules checked against lez.brussels, vlaanderen.be and slimnaarantwerpen.be.

- **Italy** – ZTL, Area B and Area C: © Comune di Milano; ZTL: © Comune di Bologna,
  © Comune di Genova; ZTL Firenze: © Comune di Firenze; ZTL Centro Storico and Fascia Verde (Rome): © Roma Servizi per la Mobilità;
  all CC BY 4.0. Area B/C rules checked against public sources; Rome and Florence rules pending human review.

- **Italy** – ZTL Bergamo: © Comune di Bergamo, dati.lombardia.it, CC BY 4.0; ZTL Trento: © Comune di Trento, CC BY 4.0.
- **Italy** – ZTL Torino: © Città di Torino, Geoportale, CC BY 4.0.
- **Portugal** – Zonas de Emissões Reduzidas: Município de Lisboa, dados.gov.pt, CC BY.
- **Spain** – ZBE perimeters and rules from the national feed: Dirección General de Tráfico, Punto de Acceso Nacional (nap.dgt.es), CC BY 4.0.
- **Spain** – ZBE Madrid, ZBEDEP Distrito Centro and Plaza Elíptica: © Ayuntamiento de Madrid, datos.madrid.es / geoportal.madrid.es, CC BY 4.0.
- **Spain** – ZBE Zaragoza: Origen de los datos: Ayuntamiento de Zaragoza (actualizado 15/07/2025), under the city's general reuse conditions.
- **England** – Clean Air Zones: contains public sector information licensed under the Open Government Licence v3.0 (Transport for West Midlands, Bristol City Council, Sheffield City Council).
- **Denmark** – Miljøzoner: © Københavns Kommune, © Aarhus Kommune (opendata.dk), CC BY 4.0.
  Access rule (no DGT label banned on working days 07:00-20:00) from public sources, pending human review.

Each source's exact attribution text is also in `zones.v2.json` (`sources[].attribution`).
