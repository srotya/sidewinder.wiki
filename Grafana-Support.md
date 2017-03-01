Sidewinder comes with Grafana data source. The data source provides connectivity to a given Sidewinder database as well as a visual editor for crafting queries. Sidewinder has an specially crafted API to support Grafana.

Grafana-Sidewinder queries are based on a REST API and not SQL.

### How to Install?
1. Make sure to install Grafana 4.0 or above, Grafana downloads are available here: http://grafana.org/download/
2. Download the Sidewinder datasource plugin for Grafana via Maven central (zip file): http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22sidewinder-grafana%22
3. Unzip the contents from the zip above to <grafana install>/public/app/plugins/datasource/sidewinder
4. Start Grafana

