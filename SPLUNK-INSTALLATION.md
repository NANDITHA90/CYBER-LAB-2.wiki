# SPLUNK
- Splunk is a software platform designed for searching, monitoring, and analyzing machine-generated data. 
- It enables organizations to gain insights into their data through a user-friendly interface, making it easier to visualize, correlate, and extract valuable information from large datasets. 
- Splunk is widely used for various purposes, including IT operations, security, business analytics etc.

## SPLUNK USAGE
- Log Management
- Security Information and Event Management (SIEM)
- IT Operations and Monitoring
- Log Monitoring and perform Incident Response
- Customized Dashboards can be created to analysis and investigate Logs
- Analyze data through patterns in a Analytical Manner

## SPLUNK COMPONENTS
![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/25715679-cc8d-4221-b67f-ea992afe878f)

- Indexers: Store and Index the data for fast search and monitoring purpose.
- Search Head: Interface for users to search, visualize, and analyze data.
- Deployment Server: Manages configurations and updates across multiple Splunk Instances.
- Universal Forwarder: Collect Data from various sources and send it to Splunk Indexer.
- Splunk Apps / Add-on: Plugin can be added for specific task.

## SPLUNK ARCHITECTURE 
- Forwarders: collect data from sources.
- Indexers: store and index the data.
- Search Heads: provide the interface for users to interact with and analyze the indexed data.

## SPLUNK ADVANTAGES
- Real-time Monitoring: Enables real-time monitoring and analysis of machine-generated data.
- Scalability: Distributed architecture allows horizontal scaling to handle increasing data volumes.
- Can add multiple plugins so that we can create our own customized dashboards.
- Search Capabilities: Powerful search language (SPL) for complex queries and analytics.
- Large community support and numerous pre-built apps and integrations.

## SPLUNK DISADVANTAGES
- Licensing costs can be significant for large-scale deployments.
- Setting up and maintaining Splunk in a distributed environment can be complex.
- Requires significant hardware resources, especially for large deployments.
- There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches.

## SPLUNK FEATURES
- Search Processing Language (SPL): Allows complex querying and analysis.
- Customized Dashboards: Enables creation of customizable visualizations and dashboards.
- Machine Learning Toolkit: Allows predictive analytics and anomaly detection.
- Data Ingestion: Supports various data sources and formats (logs, metrics, etc.).
- Security and Compliance: Provides features for securing data and meeting compliance requirements.

## STEPS TO INSTALL AND CONFIGURE SPLUNK

**(a)** Install SPLUNK>ENTERPRISE

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/f2463130-ffcb-4440-8822-58f3cea90ede)

**(b)** Settings > Forwarding & Receiving > Add new Receiving port : **9997**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/73c26cae-74d4-430c-83e7-5bc1d0c2ba35)



### (1) Installing Universal Forwarder...
- Using Command : **sudo dpkg -i splunkforwarder-9.1.2-b6b9c8185839-linux-2.6-amd64.deb**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/4c12a332-205c-4126-aa07-91c1a875cc7c)


### (2) Accept License...
- Using Command : **sudo ./splunk start --accept-license**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/5f077f67-825b-4b77-906e-c8f81beabf13)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/cbddbf5c-c8a4-4a33-830a-6fb024dc0dae)

### (3) Configure with 2 parameters...
- Using Command : 
  - **sudo ./splunk add forward-server 192.168.0.1:9997**
  - **sudo ./splunk add forward-server 146.190.44.172:9997**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/d08d5379-2926-440b-8a6e-13cdaf455b65)
- Using Command : **sudo ./splunk set deploy-poll 192.168.1.101:8089**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/ca5f844d-f17e-40c5-974e-26438227cae3)
 

### (4)Command What to Monitor...
- Using Command : **sudo ./splunk add monitor /var/log**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/6783bef3-20d5-4e9a-962a-110ef5d85a10)

### (5) Restart the Splunk...
- Using Command : **sudo ./splunk restart**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/e524015c-f385-4088-811b-eaf0b8bfd6ec)

### (6) Splunk Enterprise (Logs Forwarded by the Universal Forwarder in the Splunk Indexer Web Application)

- Filter : **Kali**

![vn](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/d7f83ad6-5037-42d9-bf69-010ed20f64dd)

- Filter : **index="main"**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/e600d02d-9e1c-418e-aaaa-421d59426e7e)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/41409dfc-f47f-4e93-8f68-8d0ae2238b52)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/01bfcce5-0afa-45e8-9a33-eeca9d635ddc)


