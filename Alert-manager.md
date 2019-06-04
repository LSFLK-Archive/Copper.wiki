## Alerts

We found three types of alerts in Copper system and which party should receive them.


![](https://github.com/LSFLK/Copper/blob/master/copper-docs/alerts_types.png)


**System/liveness/deployment alerts** : Which relevant to Cu hub and Sys admin and they would be handled by [Prometheus](https://prometheus.io) based alert manager. (Eg: unusual system behaviour, system failure)

**User activities/system behaviors alerts**: Relevant to Sys admin. (Eg: unusual user login, unusual traffic)

**User's activities**: Relevant to users. (Eg: suspicious logins, changes of login location or machines)


## Alert manager: Prometheus based design.  

![](https://github.com/LSFLK/Copper/blob/master/copper-docs/Prometheous%20based%20Alert%20manager.jpg)

## Most important functionalities which need alerts

Heartbeat from k8s

Heartbeat from each containers

Individual container resource consumption 

Track how site is performing over time and to identify load issues

Frequency of spams

Resources meet the least requirement for run the system (Regarding to the load)