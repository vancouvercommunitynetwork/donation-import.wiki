
|Test Data|Descriptions|Function Name|Expected Result|Pass/Fail|Comments|
|---------|-----|-------------|----|---------|------|
|Wrong **CSV** file name|program can't open or read **CSV** file or file doesn't exist|csvFile.openCsvFile |returns False|||
|Wrong **CSV** file name|program can't open or read **CSV** file or file doesn't exist|main.executeAddTransaction |returns False|||
|Correct **CSV** file name|**CSV** file name is correct and exists|csvFile.openCsvFile |returns True|||
|No Connection To database|There is not any connection to database |database.addTransactionToDatabase|returns False|||
|Donor with previous record| donor has already a record in the database matching **last name, first name and street address**|database.getDonorID|Returns the **ID#** of the donor|||
|Donor with multiple record| donor has multiple records in the database|database.getDonorID|returns False|||
|Donor without previous record|donor does not exist in the database using **last name, first name and  Address**|database.getDonorID|returns False|||
|Donor without previous record|donor does not exist in the database using **last name, first name and  Address**|database.createDonor|Program returns the Donor **ID#**|||
|Correct **donor ID** and **donor Details** in **CSV** file| Program is successful in adding Money Brought transaction for a donor|Program returns the message **Successful in adding transaction...**||||
|Incorrect **donor ID** or **donor Details** in **CSV** file| Program fails in adding Money Brought transaction for a donor |Error message appears **Error in adding transaction for donor first name and donor last name**||||
|Incorrect **database information**| Program fails in opening database |Error message appears **Error connecting to database with the following parameters:Host,User name,Database name**||||
|correct **database information**| Program can open database based on **host,user name ,password,database name**  |program connects to database and outputs the SQL object name||||
