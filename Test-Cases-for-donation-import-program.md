
|Test Data|Descriptions|Function Name|Expected Result|Pass/ Fail|Comments|
|---------|-----|-----|----|---------|------|
|Wrong **CSV** file name|program can't open or read **CSV** file or file doesn't exist|csvFile .open CsvFile |returns False|||
|Wrong **CSV** file name|program can't open or read **CSV** file or file doesn't exist|main. execute Add Transaction |returns False|||
|Correct **CSV** file name|**CSV** file name is correct and exists|csvFile. open CsvFile |returns True|||
|Incorrect **database information**| Program fails in opening database with parameters **Host,User name,Database name** |database .connect To DB|returns False|||
|No Connection To database|There is not any connection to database |database. add Transaction To Database|returns False|||
|correct **Database Information** and **Donor Details** | Program can open database,get donor ID and add transaction details|database. add Transaction To Database|retuens True||
|Incorrect **donor ID** or **donor Details** in **CSV** file |Error in adding Transaction details to Database|database. add Transaction To Database|retunes False||
|Donor with previous record| donor has already a record in the database matching **last name, first name and street address**|database. __get Donor ID|Returns the **ID#** of the donor|||
|Donor with multiple record| donor has multiple records in the database|database. __get Donor ID|returns False|||
|Donor without previous record|donor does not exist in the database using **last name, first name and  Address**|database. __get Donor ID|returns False|||
|Donor without previous record|donor does not exist in the database using **last name, first name and  Address**|database. __create Donor|Program returns the Donor **ID#**|||
|No Connection To database|There is not any connection to database |database. __add Transaction Details|returns False|||
|Correct **donor ID** and **donor Details** in **CSV** file|Program add the transaction details to Money Brought transaction for a donor|database. __add Transaction Details|returns True|||
|Incorrect **donor ID** or **donor Details** in **CSV** file| Program fails in adding Money Brought transaction for a donor |database. __add Transaction Details|returns False|||


