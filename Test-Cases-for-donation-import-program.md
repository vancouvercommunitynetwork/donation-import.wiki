 
   
| Test Data   |      Descriptions      |  Expected Result |Pass/Fail|Comments|
|--------------|----------------------|----------------|:-------:|-------------|
|Wrong file |program can't open or read **CSV** file or file doesn't exist|Error message appears **Error in opening/reading CSV file. Check if file exists...** |||
|Correct file name|**CSV** file name is correct and exists|program opens **CSV** file to read records |||
|No Connection To database|There is not any connection to database |Error message is changed to **No database connection yet...**|||
|donor without previous record|donor does not exist in the database using **last name, first name and street address**|Program create donor information from csv file: **Donor First Name, Donor Last Name, Donor Address 1, Donor City, Donor Province, Donor Postal/Zip Code**|||
|donor with previous record| donor has already a record in the database matching **last name, first name and street address**|Program returns the **ID#** |||
|donor with multiple record| donor has multiple records in the database|Program returns the **ID#** matching **last name, first name and street address**|||
|Successful **Money_Brought_In** transaction| Program is successful in adding Money Brought transaction for a donor|Program returns the message **Successful in adding transaction...**|||
|Unsuccessful **Money_Brought_In** transaction| Program fails in adding Money Brought transaction for a donor |Error message appears **Error in adding transaction for donor first name and donor last name**|||
|Unsuccessful open database| Program fails in opening database |Error message appears **Error connecting to database with the following parameters:Host,User name,Database name**|||
|Successful open database| Program can open database based on **host,user name ,password,database name**  |program connects to database and outputs the SQL object name**|||
|Unsuccessful close database| Program fails in closing database |Error message appears **ERROR in closing the database...**|||