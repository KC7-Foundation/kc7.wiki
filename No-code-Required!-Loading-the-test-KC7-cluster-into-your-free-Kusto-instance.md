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

# Download the training guide

[![KC7 training guide](https://github.com/kkneomis/kc7/blob/master/readme_assets/training%20guide.png)](https://github.com/kkneomis/kc7/raw/bb29581b7eed6dbb03e401d523142e4669c234e5/training_materials/KC7%20-%20Cyber%20Challenge%20Training.pdf)


### Want more datasets?

Download other datasets in our data repository. You can find the training guides that go along with them. 

https://github.com/kkneomis/kc7_data




