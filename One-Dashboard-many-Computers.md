In this page, we describe how to build ONE dashboard with informations from MANY SBCs. 

Previously we explained here how to [connect ONE Grafana to MANY SBCS](https://github.com/renaudrenaud/pi-hosted_rpi_monitor/wiki/Rpi-Docker-Monitor) in order to monitor plenty of computers from one computer.

Now, we are going to build something like the image below, one Synthetic Dashboard showing data from different computers:

![SBC Metrics_01](https://user-images.githubusercontent.com/9823965/199639331-4748d3c2-9df7-4241-95ca-e836b01bd781.png)


***


## Prerequisites

To graph data from different SBCs you need:
* rpi-monitor stack installed on each computer you want to monitor
* the prometheus port mapped (ie: 9090:9090) on each SBC
* one Grafana container running on an SBC
* in Grafana: one prometheus data source pointing to each SBC you want to monitor
* in grafana: the original [dashboard from oijkn](https://github.com/oijkn/Docker-Raspberry-PI-Monitoring/tree/main/grafana)
 
![SBC Metrics_02](https://user-images.githubusercontent.com/9823965/199643900-6660003d-3300-4064-893e-010eb0897117.png)

Some documentation about how to manage the data sources are [readable on this page](https://github.com/renaudrenaud/pi-hosted_rpi_monitor/wiki/Rpi-Docker-Monitor).



***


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
1. click Add Panel
2. click Add a new row

![rpi_synth_01](https://user-images.githubusercontent.com/9823965/199661776-61f0ebe0-85bd-4dd0-832e-98a659c6c4a9.png)

Rows are convient because they help to organize the dashboard. You can open or close a row and, very important point, the panels in a closed row are "inactive": they do not request data from a data source and grafana do not render them. It means you can have 100 rows with 10 panels in a dashboard and when you load it, at the moment de rows are closed, no data is loaded from the data source. Otherwise it could take a lot of time to show the dashboard, 1000 data request to wait.

Below, a dashboard with 5 rows and only 2 are open:

![rpi_synth_02](https://user-images.githubusercontent.com/9823965/199663467-1efea0d3-7a3b-4923-b745-b193cd04d0cf.png)

You've already understood: for our Synthetic Dashboard, we are going to use **ROWS**.


***



## Building the Synthetic Dashboard

As explained in the prerequisites, you already have the [oijkn dashboard](https://github.com/oijkn/Docker-Raspberry-PI-Monitoring/tree/main/grafana) in your Grafana and all the distinct data sources are configured.

So browse the dashboards list and open this one, then on top right click on **Dashboard Settings**

![rpi_monitor_08](https://user-images.githubusercontent.com/9823965/199664382-dab60c57-be1e-4b3e-b41c-b6342519b4b3.png)

Then use the **Save As** button to create a copy of this dashboard. Find a nice name for the Dashboard and save it.

![rpi_synth_03](https://user-images.githubusercontent.com/9823965/199664980-2d4e6378-cce6-42f7-a1f2-6f0392fe89c0.png)


### Deleting all the panels we do not want

We want only the first line panels, we want to delete all the other panels. Click on the title of the panel and then use **Remove**":

![rpi_synth_04](https://user-images.githubusercontent.com/9823965/199665626-2e24c2ca-28d6-4442-9b1b-24a6791e8c96.png)

Repeat for each panel except the ones in the first line. After few clicks, you dashboard is like this:

![rpi_synth_05](https://user-images.githubusercontent.com/9823965/199666203-641fbd0e-9343-48e2-88fc-edbdac037362.png)

### Managing a new row

Then use **Add panel** and **Add a new row**

![rpi_synth_01](https://user-images.githubusercontent.com/9823965/199666572-eefd3ab2-2f46-4d32-bd77-bcd8055a3281.png)

The result is visible below,the panels are now in a row:

![rpi_synth_06](https://user-images.githubusercontent.com/9823965/199666860-54d12f35-5278-45a8-8baa-526387909d15.png)

Click on the Row settings:

![rpi_synth_07](https://user-images.githubusercontent.com/9823965/199667255-b663c3dc-6a33-433f-a93a-0bdcaca9f712.png)

And then name your row:

![rpi_synth_08](https://user-images.githubusercontent.com/9823965/199667456-7101ea40-bc5c-4c31-a8d7-283b6c5b52ba.png)

Nice:

![rpi_synth_09](https://user-images.githubusercontent.com/9823965/199667873-cd080e80-8b1a-40ef-9592-c0dbf22afe00.png)


### Adding Another Row

Before adding some panels, we are going to add a new row to the dashboard (add panel, add a new row). Name it (ie: "Ender 3"). Then... If you click on the new row on the left:

![rpi_synth_10](https://user-images.githubusercontent.com/9823965/199668566-fbfd78b2-0913-4c0f-886c-73e779777e6f.png)

A kind of handle appears on the right:


![rpi_synth_11](https://user-images.githubusercontent.com/9823965/199668819-26317caa-69a7-4b79-9174-afadbe064c00.png)

Use this handle do move it below the first row.

### Panel Duplication

Click the panel title then **More** then **Duplicate**:

![rpi_synth_12](https://user-images.githubusercontent.com/9823965/199673929-5abb980c-2e98-44ae-9d5f-1337eb8e13e1.png)


The result is a new panel, but the presentation is bit...

![rpi_synth_13](https://user-images.githubusercontent.com/9823965/199674236-08ee6ca4-e232-47c2-8d74-87350bb80f5d.png)


Grab the new panel (use the title) and move it on the added row:

![rpi_synth_14](https://user-images.githubusercontent.com/9823965/199674615-ee64eb15-c338-4376-a0fe-9ccb3dfe42fd.png)


### data source selection

We want to show the data from another data source that the one currently defined. For this click on the title then **Edit**:

![rpi_synth_15](https://user-images.githubusercontent.com/9823965/199675184-cda353dc-c7ea-4be5-8291-f1d8ae772fb3.png)


Then select another data source and **Apply**:

![rpi_synth_16](https://user-images.githubusercontent.com/9823965/199675595-128f87e8-4230-42e2-8451-03ff58fdb5d9.png)


Congratulations, this panel is showing information from another data source!

![rpi_synth_17](https://user-images.githubusercontent.com/9823965/199675893-7b4c9e93-e5fd-4b4b-b8d9-d9d6361bb204.png)

Well, well, well... Now you have to repeat for the other panels. Of course you can do this in many other ways. But for your first dashboard experience, you've learn the hard way: congrats!

Final word, I've prepared a [template](https://github.com/renaudrenaud/pi-hosted_rpi_monitor/tree/main/templates) with 3 rows of panel, you just have to change the data source.

