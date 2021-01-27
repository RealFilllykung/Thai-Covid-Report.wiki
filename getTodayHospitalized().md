# Description
This command is to get today's new hospitalized case
# Sample Usage
>todayInfected.js
```javascript
//Import the package
const thaiCovid = require('thai-covid-report')

//Use the command to get amount of people who get hospitalized today
thaiCovid
    .getTodayHospitalized()
    .then(newHospitalized => 
        {
            //The newHospitalized type is integer
            console.log('Today hospitalized: ' + newHospitalized)
        }
    )
```