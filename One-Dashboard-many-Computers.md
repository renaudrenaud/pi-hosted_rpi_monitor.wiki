In this page, we describe how to build ONE dashboard with informations from MANY SBCs. 

Previously we explained here how to [connect ONE Grafana to MANY SBCS](https://github.com/renaudrenaud/pi-hosted_rpi_monitor/wiki/Rpi-Docker-Monitor) in order to monitor plenty of computers from one computer.

Now, we are going to build something like the image below, one Synthetic Dashboard showing data from different computers:

![SBC Metrics_01](https://user-images.githubusercontent.com/9823965/199639331-4748d3c2-9df7-4241-95ca-e836b01bd781.png)

## Prerequisites

To graph data from different SBCs you need:
* rpi-monitor stack installed on each computer you want to monitor
* the prometheus port mapped (ie: 9090:9090) on each SBC
* one Grafana container running on an SBC
* in Grafana: one prometheus data source pointing to each SBC you want to monitor
* in grafana: the original [dashboard from oijkn](https://github.com/oijkn/Docker-Raspberry-PI-Monitoring/tree/main/grafana)
 
![SBC Metrics_02](https://user-images.githubusercontent.com/9823965/199643900-6660003d-3300-4064-893e-010eb0897117.png)

Some documentation about how to manage the data sources are [readable on this page](https://github.com/renaudrenaud/pi-hosted_rpi_monitor/wiki/Rpi-Docker-Monitor).

## Few things before we start

Grafana offers a [huge documentation](https://grafana.com/docs/grafana/latest/) but I am pretty sure you will never read it. So please find below few lines of my understanding of Grafana.

* Grafana manages dashboards
* Each dashboards contains one or more panels
* Each panel can show a table (like the one from a relational database request) or graphic representation and even a static panel with Markdown text inside
* Each panel is connected to a data sources
* Grafana can manages many data sources, Prometheus but also PostgreSQL, MySQL, Microsoft SQL Server, Elasticsearch, InfluxDB etc... ([data source documentation](https://grafana.com/docs/grafana/latest/datasources/))

So, for our own needs, we can build a dashboard with synthetic information from different prometheus data source, it means we can monitor many SBCs with the same Dashboard.

## Two lines about Rows

In Grafana we can add a new panel (to show data from data source), but we can also add a new ROW:

![rpi_synth_01](https://user-images.githubusercontent.com/9823965/199661776-61f0ebe0-85bd-4dd0-832e-98a659c6c4a9.png)



