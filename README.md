# Grafana

This is my internal grafana docker image

I only need to run migrate.sh to move the initial set of commits.


/grafana-data
contains the grafana database, this file is very important as it contains all configurations from my dashboards

# ENV File
the .env is stored in 1password. 1Password must be open to mount the .env before rebuilding the docker image

# Backup
How to take a backup
```
sqlite3 grafana-data/grafana.db ".backup 'backup/grafana-$(date +%F).db'"
```


## Recover from backup
1. Download from GitHub: https://github.com/JeromeLefebvre/Docker-Grafana
2. Create a "grafana-data" folder
3. Migrate the latest database to this folder
4. ./build and verify if everything is working out fine

## Disabling plugins

See the names of current plugins
```zsh
docker exec grafana sh -c \
  'find /usr/share/grafana -name plugin.json -exec grep -h "\"id\":" {} \; | sort -u'
```

Verify the names of plugin
```
curl -s -u admin:yourpass 'http://localhost:3000/api/plugins?type=datasource' | jq -r '.[].id'
```
```
   "id": "cloudwatch",
    "id": "grafana-azure-monitor-datasource",
    "id": "grafana-postgresql-datasource",
    "id": "grafana-testdata-datasource",
    "id": "graphite",
  "id": "alertlist",
  "id": "alertmanager",
  "id": "annolist",
  "id": "barchart",
  "id": "bargauge",
  "id": "candlestick",
  "id": "canvas",
  "id": "cloudwatch",
  "id": "dashboard",
  "id": "dashlist",
  "id": "debug",
  "id": "flamegraph",
  "id": "gauge",
  "id": "geomap",
  "id": "gettingstarted",
  "id": "grafana",
  "id": "grafana-azure-monitor-datasource",
  "id": "grafana-testdata-datasource",
  "id": "graphite",
  "id": "heatmap",
  "id": "histogram",
  "id": "live",
  "id": "logs",
  "id": "logstable",
  "id": "mixed",
  "id": "news",
  "id": "nodeGraph",
  "id": "piechart",
  "id": "stat",
  "id": "state-timeline",
  "id": "status-history",
  "id": "table",
  "id": "text",
  "id": "timeseries",
  "id": "traces",
  "id": "trend",
  "id": "welcome",
  "id": "xychart",
```


Useful to conmpare what is in the ENV GF_PLUGINS_DISABLE_PLUGINS and the actual names of plugins.

curl -s -u admin:'oxpAJeKPR-6dG49*-*PfT!qm9' 'http://localhost:3000/api/plugins?type=datasource' | jq -r '.[].id'

``alertmanager
grafana-azure-monitor-datasource
cloudwatch
motherduck-duckdb-datasource
elasticsearch
stackdriver
grafana-pyroscope-datasource
graphite
influxdb
jaeger
loki
mssql
mysql
opentsdb
grafana-postgresql-datasource
prometheus
tempo
grafana-testdata-datasource
zipkin
```

## TigerData (Docker-PostgreSQL)

`provisioning/` で TigerData のデータソースとダッシュボードを登録する。

- `provisioning/datasources/tigerdata.yaml`: 標準の PostgreSQL データソース（TimescaleDB オプション有効）。接続先は `host.docker.internal:3002`、ユーザー `grafana_ro`
- `provisioning/dashboards/tigerdata/weight-monitoring-tigerdata.json`: フォルダー「TigerData」の「Weight Monitoring (TigerData)」。provisioning なので UI での変更は保存されない。JSON を直す
- `.env` に `TIGERDATA_GRAFANA_PASSWORD`（Docker-PostgreSQL/.env の `GRAFANA_RO_PASSWORD` と同じ値）を追加する

起動手順は ~/GitHub/Docker-PostgreSQL/README.md。TigerData が止まっていても Grafana は起動する（TigerData のパネルだけがエラーになる）。


## Trivy
purlsのパスを調べる方法
```
trivy image --format json local/grafana-duckdb | jq -r '.Results[].Vulnerabilities[]? | select(.PkgName=="stdlib") | .PkgIdentifier.PURL'

```