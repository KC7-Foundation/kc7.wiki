```kql // Update name in employees (check first but dont actually make changes)
.update table Employees delete D append A with(whatif=true) <|
let D = Employees
| where name == "Jessica Primm";
let A = D
| extend name = "Jessica Rabbit";

// Update name in employees (actually name the change)
.update table Employees delete D append A <|
let D = Employees
| where name == "Jessica Primm";
let A = D
| extend name = "Jessica Rabbit";


.update table Email delete D append A with(whatif=true) <|
let D = Email
| where recipient == "johanna.karlsson@framtidxdevcorp.com";
let A = D
| extend recipient = "johanna_karlsson@framtidxdevcorp.com";

// replace recipient
.update table Email delete D append A  <|
let D = Email
| where recipient == "johanna.karlsson@framtidxdevcorp.com";
let A = D
| extend recipient = "johanna_karlsson@framtidxdevcorp.com";

// replace sender
.update table Email delete D append A  <|
let D = Email
| where sender == "alex.johnson@framtidxdevcorp.com";
let A = D
| extend sender = "alex_johnson@framtidxdevcorp.com"
| extend  reply_to = "alex_johnson@framtidxdevcorp.com";

// update timestamp in PassiveDns
.update table PassiveDns delete D append A  <|
let D = PassiveDns
| where domain == "greenprojectnews.net"
| where ip == "239.72.6.37"
| limit 1;
let A = D
| extend timestamp = datetime_add('minute', -10, timestamp);


.update table FileCreationEvents delete D append A  <|
let D = FileCreationEvents
| where sha256 == "5d41402abc4b2a76b9719d911017c593";
let A = D
| extend sha256 = "c470e4672f9632c01ee5b3c57e031d6fe0ece1815b49ab6690ba65bcd2153bef";