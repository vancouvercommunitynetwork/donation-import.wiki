 
   
| Test Data   |      Descriptions      |  Expected Result |Pass/Fail|Comments|
|--------------|----------------------|----------------|:-------:|-------------|
|Wrong file |program can't open or read **CSV** file or file doesn't exist|Error message appears **Error in opening/reading CSV file. Check if file exists...** |||
|Correct file name|**CSV** file name is correct and exists|program opens **CSV** file to read records |||
|No Connection To database|There is not any connection to database |Error message is changed to **No database connection yet...**|||
|donor without previous account|There isn't any donor information in the database |Program create donor information from csv file for table "Individuals"
from CSV: Donor First Name, Donor Last Name, Donor Address 1, Donor City, Donor Province, Donor Postal/Zip Code |||

