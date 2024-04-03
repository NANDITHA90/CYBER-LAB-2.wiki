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

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/aef4b877-8de6-44cc-9d55-85fe6d89deea)

- Using Command : **sudo dpkg -i splunkforwarder-9.2.1-78803f08aabb-linux-2.6-amd64.deb**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/fe393c90-95b4-4097-849e-39090c3df4d5)


### (2) Accept License...
- Using Command : **sudo ./splunk start --accept-license**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/d3fc3ded-0c5e-46f4-b61f-d7f54df03af4)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/c90daabb-6763-4f44-b423-ac77795e880a)

### (3) Check Status

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/a3f9ee42-52e4-467a-8d59-818a3d54d56f)

> RUNNING

### (4) Configure with 2 parameters...
- Using Command : 
  - **sudo ./splunk add forward-server 192.168.29.184:9997**
  - **sudo ./splunk add forward-server 146.190.29.184:8090**

> `192.168.29.184` ---> Laptops IP Address (Windows 11) (Where the Enterpriser is Installed)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/0bdae910-a42e-4493-a5cc-48da14f74839)

- Using Command : **sudo ./splunk set deploy-poll 192.168.29.184:8089**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/ad3b9d0c-0fa7-4550-bbd4-9ec2d3c05921)

### (4)Command What to Monitor...

- Using Command : **sudo ./splunk add monitor /var/log**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/a881a2d9-398b-474e-8992-561cc1c613d0)

### (5) Restart the Splunk...

- Using Command : **sudo ./splunk restart**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/f25d6068-6901-4fe7-af59-49423bd5fe80)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/61f859d6-be4a-4b39-80e4-2f86f272ac48)

> Also Try Some Update

### (6) Splunk Enterprise (Logs Forwarded by the Universal Forwarder in the Splunk Indexer Web Application)

- Filter : **Kali**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/812089fd-1d2d-4a20-8bbc-d8199c8dd739)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/efc2d9cc-6b55-41a1-87ee-2c7b8063e93e)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/f0a4c96b-4e96-4fe0-9fb6-a4a28dea210e)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/ed756473-b36d-44bf-a6be-b1bc435e0b4d)


- Filter : **index="main"**

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/60728fe0-6c0d-405d-b09d-98f0e0a47f59)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/20cd1461-bf6a-494f-a7ed-7cbe5d8e5508)

![image](https://github.com/NANDITHA90/CYBER-LAB-2/assets/85455463/461df9f7-8cce-4351-ab72-fe86d411c8a8)


***



