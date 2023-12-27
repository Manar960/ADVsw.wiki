# Data Collection

# Description
This part is responsible for collecting user data, either by manually inputting it or by uploading an image.

# APIs
**Routes APIs**
| URL | Method | Description |
|----------|----------|----------|
| `/api/dataSources/` | `Post` |  Create a new DataSource|
| `/api/environment/` | `Post` |  Create a new Environment|
| `/api/img/{fileName}` | `Post` | Up lode image|
| `/api/dataSources/{DataSourceID}` | `Get` | Get a DataSource by`<ID>` |
| `/api/environment/{EnvironmentID}` | `Get` | Get  Environment by`<ID>` |
| `/api/img/list/{fileName}` | `Get` | Get image` |
| `/api/dataSources/{DataSourceID}` | `Put` | Update a DataSource by <`ID` > |
| `/api/environment/{EnvironmentID}` | `Put` | Update a Environment by <`ID` > |
| `/api/dataSources/{DataSourceID}` | `Delete` | Delete a DataSource profile by <`ID` >|
| `/api/environment/{EnvironmentID}` | `Delete` | DELETE Environment by <`ID` >|
| `/api/img/{fileName}/{imageName}` | `Delete` | Delete image|

***
# Testing
![POST Status](https://img.shields.io/badge/POST-http://localhost:3000/api/dataSources-blue) 
![image](https://github.com/Manar960/ADVsw/assets/93814390/add4a855-810a-4175-a7d6-ca84429f215f)

***
![POST Status](https://img.shields.io/badge/POST-http://localhost:3000/api/environment-blue) 
![image](https://github.com/Manar960/ADVsw/assets/93814390/09c78833-0d01-4a47-960e-d92273d33b0d)
***

![POST Status](https://img.shields.io/badge/POST-http://localhost:3000/api/img/WindSpeed-blue) 
![image](https://github.com/Manar960/ADVsw/assets/93814390/7363f725-1481-4a57-9623-1e4795f8c7cc)
***
![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/dataSources/1-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/367ed5aa-613f-467f-8df5-23cac4f2dbd3)
***
![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/environment/4-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/953941df-d4d5-4b93-9742-9348c89260cc)
***
![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/img/list/AirQuality-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/bd9914ee-5bf3-41ef-ba66-68089ae6855a)
***
![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/dataSources/1-green)
![image](https://github.com/Manar960/ADVsw/assets/93814390/72091e55-d16d-4a04-bdd4-8ddfd772fb75)
***
![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/environment/4-green)
![image](https://github.com/Manar960/ADVsw/assets/93814390/3552ba89-ce4e-4cab-bc5f-a5696210c1f8)
***
![DELETE Status](https://img.shields.io/badge/DELETE-http://localhost:3000/api/dataSources/9-red)
![image](https://github.com/Manar960/ADVsw/assets/93814390/6498dcad-3a65-4d14-8ce8-8c4d66a9f20b)
***
![DELETE Status](https://img.shields.io/badge/DELETE-http://localhost:3000/api/environment/4-red)
![image](https://github.com/Manar960/ADVsw/assets/93814390/53f2c82a-e449-47f6-a8af-6dd869af0034)
***
![DELETE Status](https://img.shields.io/badge/DELETE-http://localhost:3000/api/img/WindSpeed/Screenshot from 2023-11-06 19-47-16.png-red)
![image](https://github.com/Manar960/ADVsw/assets/93814390/9f865ccd-f98d-48b7-ade0-df7db62099b9)