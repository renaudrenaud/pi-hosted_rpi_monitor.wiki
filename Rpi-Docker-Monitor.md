Raspberry Pi Docker Monitor is one of the stack offered by pi-hosted Templates list.

it is "_A monitoring solution for Docker hosts and containers with [Prometheus](https://prometheus.io/), [Grafana](http://grafana.org/), [cAdvisor](https://github.com/google/cadvisor), [NodeExporter](https://github.com/prometheus/node_exporter)_".

NovaSpirit as a video on the subject: [Raspberry Pi Docker Monitoring](https://www.youtube.com/watch?v=IoD3vFuep64&list=PL846hFPMqg3jwkxcScD1xw2bKXrJVvarc&index=8) and some [documentation is already here](https://github.com/novaspirit/pi-hosted/blob/master/docs/rpi_docker_monitor.md)

Grafana is used to show the monitoring information via a dashboard:

![rpi_monitor_00](https://user-images.githubusercontent.com/9823965/199174248-5c349ca5-23c4-49ed-90db-52299eb949b5.png)


***


## When you have more than one SBC

if you jumped into the raspberry bandwagon few years ago for sure today you have many cards in your home lab.

If you install the monitoring stack many SBC, it means you install the 4 containers:

![rpi_monitor_01](https://user-images.githubusercontent.com/9823965/199181635-f3c54a5d-a3d2-4fca-b34b-6b0040d52d5f.png)

But when you have many SBC, maybe it's better to use only one **Grafana** to show the different dashboards from each card. This way, there is plenty of positive side effects:
* you can remove grafana container on each cards, except the one dedicated to grafana, and save few CPU and RAM
* you can use the grafana "kiosk" function to show each dashboard (one dashboard for one card) as a playlist
* you can build your own dashboard (or more) with the information from different cards, a dashboard like that:

![rpi_monitor_02](https://user-images.githubusercontent.com/9823965/199195685-9f51516f-3c89-417e-8744-05d7abcf043d.png)


***

## How to "one Grafana for many Dashboards"

When the Stack is installed on 2 (or more) SBCs: 
* you have to decide which card will run Grafana
* on the others Single Board Computers, in portainer:
* * remove the grafana container
* * map the prometheus port, for example 9090:9090 as shown below:

![rpi_monitor_03](https://user-images.githubusercontent.com/9823965/199196480-690d1c51-09fd-44c9-a6cb-9ad06bd534e1.png)


When it's done, on the dedicated Grafana card follow these steps documented below:
* in Grafana, add a new prometheus source
* copy the initial dashboard and create a new one
* for each panel in the new dashboard change the "local" data source for the new one



### Adding a new prometheus source in Grafana

In Grafana, select in the Configuration "Data Sources":

![rpi_monitor_04](https://user-images.githubusercontent.com/9823965/199197735-ea82d281-4ef3-4d29-b9f1-2ca8e0d4d64a.png)


Then click on the button "Add data sources" and select Prometheus:

![rpi_monitor_05](https://user-images.githubusercontent.com/9823965/199198476-d0e237c5-a715-475d-b650-d51e29e3da02.png)


Then:
* give a name to your datasource
* indicate the ip and port for the "distant" card


![rpi_monitor_06](https://user-images.githubusercontent.com/9823965/199199100-dd271635-e02b-40c0-8f7c-9a0d61f876f5.png)


Ok, when we have some different data sources, we can have the list. The first one is the local one, the others are from other SBC where the stack is installed, with grafana removed and prometheus exposing a port:

![rpi_monitor_07](https://user-images.githubusercontent.com/9823965/199199771-0e807c6a-fe92-4cd8-9ba7-c4c2cfe3e43b.png)






