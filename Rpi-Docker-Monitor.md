
One of the "stack" in the list of Templates is "Raspberry Pi Docker Monitor":

![x16_00](https://user-images.githubusercontent.com/9823965/199173717-d9559654-8db1-403c-ae91-b2d05232ecb7.png)


When the stack is installed, you can have a lot of informations relative to your Single Board Computer (SBC):

![rpi_monitor_00](https://user-images.githubusercontent.com/9823965/199174248-5c349ca5-23c4-49ed-90db-52299eb949b5.png)


***


## When you have more than one SBC

The stack is build on 4 containers:

![rpi_monitor_01](https://user-images.githubusercontent.com/9823965/199181635-f3c54a5d-a3d2-4fca-b34b-6b0040d52d5f.png)

But when you have many SBC, maybe you prefer to use only one grafana to show the different dashboards from each card instead of many grafana, each one installed on a SBC? And maybe when one Grafana is able to connect to all the SBCs you can build a Dashboard for monitoring ALL the SBCs?

And as a side effect, you mutualise Grafana, it's no more required to install it on each SBC, just one instance is enough.


***


## One Grafana for many Dashboards

When the Rpi Docker Monitor is installed on 2 (or more) SBCs: 
* you have to decide which card will stay with Grafana - we name it OPZ2 for example
* on the other SBC - codename Pi800 - in portainer:
* * remove the grafana container
* * map the prometheus port, for example 9090:9090

When it's done, on the card with Grafana:
* in Grafana, add a new prometheus source
* copy the initial dashboard and create a new one
* for each panel in the new dashboard change the "local" data source for the new one













