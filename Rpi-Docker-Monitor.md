Raspberry Pi Docker Monitor is one of the stack offered by pi-hosted Templates list, based on the [work from oijkn](https://github.com/oijkn/Docker-Raspberry-PI-Monitoring).

It is "_A monitoring solution for Docker hosts and containers with [Prometheus](https://prometheus.io/), [Grafana](http://grafana.org/), [cAdvisor](https://github.com/google/cadvisor), [NodeExporter](https://github.com/prometheus/node_exporter)_".

NovaSpirit has a video on the subject: [Raspberry Pi Docker Monitoring](https://www.youtube.com/watch?v=IoD3vFuep64&list=PL846hFPMqg3jwkxcScD1xw2bKXrJVvarc&index=8) and some [documentation is already here](https://github.com/novaspirit/pi-hosted/blob/master/docs/rpi_docker_monitor.md).

Grafana is used to show the monitoring information via a "dashboard":

![rpi_monitor_00](https://user-images.githubusercontent.com/9823965/199174248-5c349ca5-23c4-49ed-90db-52299eb949b5.png)


***


## When you have more than one SBC

If you jumped into the raspberry bandwagon few years ago, for sure you have many Single Board Computers (SBC) in your home lab today.

And if you install the monitoring stack on many SBC, it means you install each time the 4 containers:

![rpi_monitor_01](https://user-images.githubusercontent.com/9823965/199181635-f3c54a5d-a3d2-4fca-b34b-6b0040d52d5f.png)

On this stack, let's pay attention to these two containers:

* [Prometheus](https://prometheus.io/) is a time serie database, where the monitoring information is stored
* [Grafana](https://grafana.com/) is difficult to define, let's say it manages dashboards using data from many data sources.

But when you have many SBC, maybe it's better to use only one **Grafana** connected to many **Prometheus**, in order to show, from one Grafana, the different monitoring information from each card. This way, there is plenty of positive side effects offered to your consideration:
* you can remove grafana container on each cards, except the one dedicated to grafana, and save few CPU and RAM
* you can use the grafana "kiosk" function to show each dashboard (one dashboard for one card) as a playlist
* you can build your own dashboard (or more) with the information from different cards, a dashboard like that:

![rpi_monitor_02](https://user-images.githubusercontent.com/9823965/199195685-9f51516f-3c89-417e-8744-05d7abcf043d.png)


***

## How to "one Grafana for plenty of SBC"

When the Stack is installed on 2 (or more) SBCs: 
* you have to decide which card will run Grafana
* on the other SBC, in portainer:
* * remove the grafana container
* * map the prometheus port, for example 9090:9090 as shown below:

![rpi_monitor_03](https://user-images.githubusercontent.com/9823965/199196480-690d1c51-09fd-44c9-a6cb-9ad06bd534e1.png)


When it's done, on the dedicated Grafana card follow these steps documented below:
* in Grafana, add a new prometheus source
* "Save as" initial dashboard to create a copy of the original
* for each panel in the new dashboard change the "local" data source for the new one

***

### Adding a new prometheus source in Grafana

In Grafana, select in the Configuration **Data Sources**:

![rpi_monitor_04](https://user-images.githubusercontent.com/9823965/199197735-ea82d281-4ef3-4d29-b9f1-2ca8e0d4d64a.png)


Then click on the button **Add data sources** and select **Prometheus**:

![rpi_monitor_05](https://user-images.githubusercontent.com/9823965/199198476-d0e237c5-a715-475d-b650-d51e29e3da02.png)


Then:
* give a name to your datasource
* indicate the ip and port for the "distant" card


![rpi_monitor_06](https://user-images.githubusercontent.com/9823965/199199100-dd271635-e02b-40c0-8f7c-9a0d61f876f5.png)


Ok, now we have different data sources! The first one is the local one, the others are from other SBC where the stack is installed, with grafana removed and prometheus exposing a port:

![rpi_monitor_07](https://user-images.githubusercontent.com/9823965/199199771-0e807c6a-fe92-4cd8-9ba7-c4c2cfe3e43b.png)

***

### "Save as" initial dashboard to create a copy of the original

Open the initial dashboard and on the top right go to the Dashboard Settings:

![rpi_monitor_08](https://user-images.githubusercontent.com/9823965/199386756-1b54e32f-2dce-4b36-af6c-3d2581cba975.png)


Then click on the **Save As** button, find a clever name for your new dashboard and click on the **Save button**:


![rpi_monitor_09](https://user-images.githubusercontent.com/9823965/199389543-45c6b42f-aec8-4eb0-ae0b-373d97691ca8.png)

***

### Changing panel data source

Open the new Dashboard you've created with **Save As** function for changing the data source. There is many ways to do the operation, but here the simpler one. This operation has to be done for each panel.

Click on the panel's title and then use **Edit** menu:

![rpi_monitor_10](https://user-images.githubusercontent.com/9823965/199390211-c5261d39-e00a-46cf-ad13-f31a7ed160c2.png)

Then on the bottom left, select the data source you want for the panel(s).

![rpi_monitor_11](https://user-images.githubusercontent.com/9823965/199390493-0ff12e1f-25c1-4d6c-9bfa-844d8506a9cd.png)

To apply this change, click on the top right button **Apply**.

Repeat for each panel.

***

### Bonus for "copy/paste" experts

If you do not want to do the data source change manually you change it directly on the json dashboard file.

Select Dashboards Settings (top right) and then click on **Json Model** button:

In the json text, search for the "datasource" key and change the old one for the new one.

![rpi_monitor_12](https://user-images.githubusercontent.com/9823965/199411916-45bfec66-1b75-44a5-965c-4b0bf7dbeedb.png)

***

## Conclusion

In this page we described how to use only one grafana to monitor different SBC. Now we know how to:
* use one grafana connected to different datasources
* change a panel datasource in the panel settings or directly in the json description dashboard

Another solution should be storing "monitoring data" only in one prometheus and build some filters on the dashboard.

Grafana is extremely powerful tool and many big organizations use it for dashboarding, monitoring or alerting. Learning a bit on it is not a waste of time.
