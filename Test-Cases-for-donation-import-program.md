
|Test Data|Descriptions|Function Name|Expected Result|Pass/Fail|Comments|
|---------|-----|-------------|----|---------|------|
|Wrong **CSV** file name|program can't open or read **CSV** file or file doesn't exist|csvFile.openCsvFile |returns False|||
|Wrong **CSV** file name|program can't open or read **CSV** file or file doesn't exist|main.executeAddTransaction |returns False|||
|Correct **CSV** file name|**CSV** file name is correct and exists|csvFile.openCsvFile |returns True|||
|No Connection To database|There is not any connection to database |database.addTransactionToDatabase|returns False|||
|correct **Database Information** and **Donor Details** | Program can open database,get donor ID and add transaction details|database.addTransactionToDatabase|retuens True||
|Donor with previous record| donor has already a record in the database matching **last name, first name and street address**|database.getDonorID|Returns the **ID#** of the donor|||
|Donor with multiple record| donor has multiple records in the database|database.getDonorID|returns False|||
|Donor without previous record|donor does not exist in the database using **last name, first name and  Address**|database.getDonorID|returns False|||
|Donor without previous record|donor does not exist in the database using **last name, first name and  Address**|database.createDonor|Program returns the Donor **ID#**|||
|Correct **donor ID** and **donor Details** in **CSV** file|Program add the transaction details to Money Brought transaction for a donor|database.addTransactionDetails|returns True|||
|Incorrect **donor ID** or **donor Details** in **CSV** file| Program fails in adding Money Brought transaction for a donor |database.addTransactionDetails|returns False|||
|Incorrect **database information**| Program fails in opening database |Error message appears **Error connecting to database with the following parameters:Host,User name,Database name**||||

