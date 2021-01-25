# Description
This command is to get the latest update date of API.
# Sample Usage
>todayUpdateDate.js
```javascript
//Import the package
const thaiCovid = require('thai-covid-report')

//Use the command to get the latest API update date
thaiCovid
    .getTodayUpdateDate()
    .then(res => 
        {
            //The res type is Date object
            const updateDate = res
            console.log('Last update: ' + updateDate)
        }
    )
```