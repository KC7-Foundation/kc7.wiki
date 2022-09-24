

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