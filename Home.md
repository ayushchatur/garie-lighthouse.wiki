# Final Project
### By: Ayush Chaturvedi , Riya Dani
### {ayushchatur,riyadn99} @vt.edu
### CS-6704
### Instructor: Dr. Gulzar



**Objective**: Real-time Identification of Divergent Performance of Web Application via Testing on Heterogeneous Platforms 
Abstract: Web applications today are not only omnipresent but face value of an organization, “downtime” is something a business today cannot  afford neither a “slow website”. Therefore it is critical for an organization to persistently monitor and test performance of a website for all the various platforms such a mobile browser, thin clients, desktop version, tablets etc. In order to do this a plethora of paid tools exist such as datadog[8], splunk[9], out of box (obviously paid) solutions from cloud providers such as AWS/AZURE etc. There are some open source solutions such as pagerduty[1], webpagetest[2], pagespeed-insights[3] and sitespeedio[10] but all these solutions lack the real time monitoring capabilities and support for alerting the stakeholders in real time. Sitespeedio is a good solution however the development and maintenance efforts are significant as it has way too many “knobs to turn” which increases its complexity and cost in terms of time and efforts. Additionally almost all of the solutions are either agent based or consumes webpage test or pagespeed insights  APIs making them hard to adapt for in-house environments in organizations behind a proxy server. This is critical for service providers such as payment gateways, cloud provisioners etc. who run billions of dollars of transactions daily. Thus we propose a solution to provide an extension to the already existing tool Garie[4] to support multiple platforms such as tablets and smartphones accompanied with the support for network speed emulation and dom context metrics with real time alerting of even logged in pages.
Garie[4] is a tool that provides in house real time run of a website in a user scheduled cron format; it is a wrapper over google lighthouse[11]. Garie uses influx-Db[5] as a single source point of data collection which is good but has its limitations. 

***

**Approach and Contribution.**


Although garie provides a mechanism for realtime collection of data, the architecture has some limitations and shortcomings.
It does not support mobile device emulation despite the provision by lighthouse.
It does not provide support for network speed emulation despite the provision by lighthouse.
It does not provide support for monitoring of logged in web pages.
Influx Db underneath is not scalable ( the distributed version of it is paid.)[6]
Influx Db cannot handle scale, with a high cardinality the memory becomes a performance bottleneck for influx Db[7]. 
It does not leverage the full capabilities of lighthouse and fall short to monitor fine grained metrics for network requests, dom content distribution etc.  
No support for real time alerting.
The entire architecture is not scalable and fault tolerant.

***

**Solutions proposed** (Final deliverables):
E2E feature support for mobile device emulation.
E2E feature support for network device emulation.
Replacement of underlying InfluxDb with elastic search to mitigate scalability and performance challenges.
Incorporation of Realtime alerting with slack and telegram. 
Support for logged in pages.
Leveraging full capabilities of lighthouse to provide fine grained metrics of network requests waterfall , dom content distribution chart etc.


***

**Task Ownership**

Ayush
Solution  Point 1,3,5
Riya
Solution  Point 2,4,6


**Task Plan Breakdown: **
Starting oct1. Below is the breakdown of 8 weeks 
* Week1 - Repository/infra. set up, Ideas discussion 
* Week2 - Solution  Point 1,2
* Week3 - Solution  Point 1,2
* Week4 - Solution  Point 3,5
* Week5 - Solution  Point 3,5
* Week6 - Solution  Point 4,6
* Week7 - Solution  Point 4,6
* Week9 - Testing and creation of PULL requests 

Note: Tasks order may change after initial planning in week 1.

***


**References:**
1. [1] PagerDuty https://www.pagerduty.com/
1. [2] Webpagetest: https://www.webpagetest.org/ 
1. [3] PageSpeed insights: https://developers.google.com/speed/pagespeed/insights/?url=https%3A%2F%2Fwww.google.com 
1. [4] Garie lighthose https://github.com/boyney123/garie-lighthouse 
1. [5] Influxdb https://www.influxdata.com/ 
1. [6 Influx DB clustering solution https://www.influxdata.com/blog/influxdb-clustering/ 
1. [7] Influx Db Memory Vs size. Influx Guide https://archive.docs.influxdata.com/influxdb/v0.11/guides/hardware_sizing/ 
1. [8]Data dog web monitoring https://docs.datadoghq.com/synthetics/guide/uptime-percentage-widget/
1. [9] Splunk Web monitoring https://splunkbase.splunk.com/app/1493/ 
1. [10] Sitespeedio https://www.sitespeed.io/ 
1. [11] Google Lighthouse Developer Tool: https://developers.google.com/web/tools/lighthouse 