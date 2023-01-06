<base target="_blank">

## Watch this short video (written instruction below)

[![KC7 Youtube Video](https://github.com/kkneomis/kc7/blob/master/readme_assets/kc7_video.png)](https://youtu.be/aHJxEHIHq0k)


## Create a free Kusto cluster

To create a free Kusto cluster all you need is either a Microsoft account (MSA) or Azure Active Directory (AAD) identity. Create your cluster here:[ https://aka.ms/kustofree](https://aka.ms/kustofree)
and copy the highlighted Cluster URI

![image](https://user-images.githubusercontent.com/9474932/192073425-f0559522-58a5-4bbf-81f7-3218f1e24154.png)


Next, click on the “Query” button, that will take you to the query editor, alternatively you can click on the link “open in Kusto Explorer” to use the Kusto Explorer desktop tool:

![image](https://user-images.githubusercontent.com/9474932/192073446-d7ffa884-1ec6-40a7-85da-d9366a5e23d0.png)


## Load the data

Paste the following KQL script into the query editor and run it. Make sure that you wait around 10 seconds for the script to complete. The script is creating a new table and loading the file located in Azure blob storage to this table. Your task is to sum the values in the “Score” column.


```kusto
..execute database script <|
// Create tables for the data
.create table ['PassiveDns']
(['ip']:string,
['domain']:string)
.create table ['Employees']
(['timestamp']:string,
['name']:string,
['user_agent']:string,
['ip_addr']:string,
['email_addr']:string,
['company_domain']:string,
['username']:string,
['role']:string,
['hostname']:string)
.create table ['OutboundBrowsing']
(['timestamp']:string,
['method']:string,
['src_ip']:string,
['user_agent']:string,
['url']:string)
.create table ['FileCreationEvents']
(['timestamp']:string,
['hostname']:string,
['sha256']:string,
['path']:string,
['filename']:string,
['size']:int)
.create table ['Email']
(['event_time']:string,
['sender']:string,
['reply_to']:string,
['recipient']:string,
['subject']:string,
['accepted']:bool,
['link']:string)
.create table ['AuthenticationEvents']
(['timestamp']:string,
['hostname']:string,
['src_ip']:string,
['user_agent']:string,
['username']:string,
['result']:string)
.create table ['InboundBrowsing']
(['timestamp']:string,
['method']:string,
['src_ip']:string,
['user_agent']:string,
['url']:string)
.create table ['ProcessEvents']
(['timestamp']:string,
['parent_process_name']:string,
['parent_process_hash']:string,
['process_commandline']:string,
['process_name']:string,
['process_hash']:string,
['hostname']:string)
// Import data
.ingest into table Email ('https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/Data/Email.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table Employees ('https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/Data/Employees.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table FileCreationEvents ('https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/Data/FileCreationEvents.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table OutboundBrowsing ('https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/Data/OutboundBrowsing.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table PassiveDns ('https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/Data/PassiveDns.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table AuthenticationEvents ('https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/Data/AuthenticationEvents.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table InboundBrowsing ('https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/Data/InboundBrowsing.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table ProcessEvents ('https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/Data/ProcessEvents.csv.gz') with 
(ignoreFirstRecord=true)
```

# Download the training guide

[![KC7 training guide](https://github.com/kkneomis/kc7/raw/master/readme_assets/kc7training.png)](https://github.com/kkneomis/kc7_data/raw/main/envolvelabs2/KC7%20Training%20-%20Envolve%20Labs.pdf)


### Want more datasets?

Download other datasets in our data repository. You can find the training guides that go along with them. 

https://github.com/kkneomis/kc7_data




