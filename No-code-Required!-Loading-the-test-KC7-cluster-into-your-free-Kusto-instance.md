<base target="_blank">

## Watch this short video (written instruction below)

[![KC7 Youtube Video](https://github.com/kkneomis/kc7/blob/master/readme_assets/kc7_video.png)](https://youtu.be/aHJxEHIHq0k)


## Create a free Kusto cluster

To create a free Kusto cluster all you need is either a Microsoft account (MSA) or Azure Active Directory (AAD) identity. Create your cluster here:[ https://aka.ms/kustofree](https://aka.ms/kustofree)
and copy the highlighted Cluster URI

![image](https://user-images.githubusercontent.com/9474932/192073425-f0559522-58a5-4bbf-81f7-3218f1e24154.png)


Next, click on the “Query” button, that will take you to the query editor, alternatively you can click on the link “open in Kusto Explorer” to use the Kusto Explorer desktop tool:

![image](https://user-images.githubusercontent.com/9474932/192073446-d7ffa884-1ec6-40a7-85da-d9366a5e23d0.png)



### Want more datasets?

Download other datasets in our data repository. You can find the training guides that go along with them. 




## Load the data

Paste the following KQL script into the query editor and run it. Make sure that you wait around 10 seconds for the script to complete. The script is creating a new table and loading the file located in Azure blob storage to this table. Your task is to sum the values in the “Score” column.


```kusto
.execute database script <|
// Create tables for the data
.create table ['PassiveDns']
    (['ip']:string,
    ['domain']:string)
.create table ['Employees']
    (['name']:string,
    ['user_agent']:string,
    ['ip_addr']:string,
    ['email_addr']:string,
    ['company_domain']:string,
    ['username']:string,
    ['hostname']:string)
.create table ['OutboundBrowsing']
    (['time']:string,
    ['method']:string,
    ['src_ip']:string,
    ['user_agent']:string,
    ['url']:string)
.create table ['FileCreationEvents']
    (['creation_time']:string,
    ['hostname']:string,
    ['md5']:string,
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
// Import data
.ingest into table Email ('https://kc7round1.blob.core.windows.net/securitylogs/Email_1_126d2962d4324c42bb9cfafd06269f8a.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table Employees ('https://kc7round1.blob.core.windows.net/securitylogs/Employees_1_fa147360d1fb40f9a7542ded3130ed8c.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table FileCreationEvents ('https://kc7round1.blob.core.windows.net/securitylogs/FileCreationEvents_1_0a8b42ecaf70413eac91829ccf9ba468.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table OutboundBrowsing ('https://kc7round1.blob.core.windows.net/securitylogs/OutboundBrowsing_1_85a22fedb985440f83293e03c4717d88.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table PassiveDns ('https://kc7round1.blob.core.windows.net/securitylogs/PassiveDns_1_1827d5cef0d94140afba115523938b66.csv.gz') with 
(ignoreFirstRecord=true)
```



### For Krusty Krab themed Dataset:
```kusto
.execute database script <|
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
.ingest into table Email ('https://kc7round1.blob.core.windows.net/securitylogs/Email_1_7ed0172cb0d84c7bb3302e5324eab7f4.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table Employees ('https://kc7round1.blob.core.windows.net/securitylogs/Employees_1_27565d378b8e4fe7919093ffbf7c4343.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table FileCreationEvents ('https://kc7round1.blob.core.windows.net/securitylogs/FileCreationEvents_1_830eabd584024cb5973536d298a2aab6.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table OutboundBrowsing ('https://kc7round1.blob.core.windows.net/securitylogs/OutboundBrowsing_1_eba5de6307c446a59ffe53a8ee92c56c.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table PassiveDns ('https://kc7round1.blob.core.windows.net/securitylogs/PassiveDns_1_165a23a0fc1a4c14b3b18c2ae6ae6ad0.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table AuthenticationEvents ('https://kc7round1.blob.core.windows.net/securitylogs/AuthenticationEvents_1_2ff563e4702c4e1a9d20bf04dd9ddc72.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table InboundBrowsing ('https://kc7round1.blob.core.windows.net/securitylogs/InboundBrowsing_1_ec724b3369944f208f5755da1b22218c.csv.gz') with 
(ignoreFirstRecord=true)
.ingest into table ProcessEvents ('https://kc7round1.blob.core.windows.net/securitylogs/ProcessEvents_1_157ed3399c8f4ef6b55ff38aeb7d30d2.csv.gz') with 
(ignoreFirstRecord=true)
```
