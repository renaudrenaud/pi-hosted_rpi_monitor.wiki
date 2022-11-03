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


