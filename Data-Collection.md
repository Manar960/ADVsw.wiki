# Data Collection

## Description
This part is responsible for collecting user data, either by manually inputting it or by uploading an image.

## Operating Procedure
The URL for each feature, the request body, and the corresponding response will be explained.

***
## DataSource
### Create DataSource
**_URL_**:\
**POST**
> http://localhost:3000/api/dataSources

**_body_**:\
`{
"SourceID" : 9,
"Sourcename" : "data reads",
"Sourcetype" : "text"
}`

**_response_**:\
`{
    "message": "Data Source ready!"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/add4a855-810a-4175-a7d6-ca84429f215f)

***

### Get a DataSource
**_URL_**:\
**GET**
> http://localhost:3000/api/dataSources/{DataSourceID}

**_response_**:\
`{
    "SourceID": 1,
    "Sourcename": "Test Source",
    "Sourcetype": "Test Type"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/367ed5aa-613f-467f-8df5-23cac4f2dbd3)



***
### Update a DataSource by ID
**_URL_**:\
**PUT**
> http://localhost:3000/api/dataSources/{DataSourceID}


**_body_**:\
`{
    "SourceID": 1,
    "Sourcename": "Test Source",
    "Sourcetype": "image"
}
`

**_response_**:\
`{
    "message": "Updated"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/72091e55-d16d-4a04-bdd4-8ddfd772fb75)


### Delete a DataSource profile by ID
**_URL_**:\
**Delete**
> http://localhost:3000/api/dataSources/{DataSourceID}


**_response_**:\
`{
    "message": "Deleted"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/6498dcad-3a65-4d14-8ce8-8c4d66a9f20b)

***
////////////////////////////////////////////////////////////
## Environment
### Create Environment
**_URL_**:\
**POST**
> http://localhost:3000/api/environment/

**_body_**:\
`{
  "DataID": 8,
  "UserID": 1,
  "SourceID": 1,
  "TimeStamp": "2023-11-03 12:00:00",
  "AirQuality": 25,
  "Humidity": 60,
  "WaterQuality": "Good",
  "BiodiversityMetrics": "High",
  "WindSpeed": 10,
  "RainFall": 0.5,
  "PollutionLevels": "Low",
  "SoilQuality": "Fertile",
  "UvIndex": 5,
  "NoiseLevels": "Low",
  "Weather": "Sunny",
  "EventDescription": "Sunny day with clear skies",
  "Note": "No notable observations"
}
`

**_response_**:\
`{
    "message": "Environment record created"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/09c78833-0d01-4a47-960e-d92273d33b0d)


***

### Get a Environment
**_URL_**:\
**GET**
> http://localhost:3000/api/environment/{EnvironmentID}

**_response_**:\
`{
    "DataID": 4,
    "UserID": 1,
    "SourceID": 1,
    "TimeStamp": "2023-11-03T10:00:00.000Z",
    "AirQuality": 25,
    "Humidity": 60,
    "WaterQuality": "Good",
    "BiodiversityMetrics": "High",
    "WindSpeed": 10,
    "RainFall": 1,
    "PollutionLevels": "Low",
    "SoilQuality": "Fertile",
    "UvIndex": 5,
    "NoiseLevels": "Low",
    "Weather": "Sunny",
    "EventDescription": "Sunny day with clear skies",
    "Note": "No notable observations"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/953941df-d4d5-4b93-9742-9348c89260cc)




***
### Update a Environment by ID
**_URL_**:\
**PUT**
> http://localhost:3000/api/environment/{EnvironmentID}


**_body_**:\
 `{
    "DataID": 4,
    "UserID": 1,
    "SourceID": 1,
    "TimeStamp": "2023-11-03T10:00:00.000Z",
    "AirQuality": 25,
    "Humidity": 60,
    "WaterQuality": "Good",
    "BiodiversityMetrics": "High",
    "WindSpeed": 10,
    "RainFall": 1,
    "PollutionLevels": "Low",
    "SoilQuality": "Fertile",
    "UvIndex": 5,
    "NoiseLevels": "Low",
    "Weather": "Sunny",
    "EventDescription": "Sunny day with clear skies",
    "Note": "good"
}`

**_response_**:\
`{
    "message": "Environment record updated"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/3552ba89-ce4e-4cab-bc5f-a5696210c1f8)

***

### Delete a Environment profile by ID
**_URL_**:\
**Delete**
> http://localhost:3000/api/environment/{EnvironmentID}


**_response_**:\
`{
    "message": "Environment record deleted"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/53f2c82a-e449-47f6-a8af-6dd869af0034)

***
///////////////////////////////////////////////////////////
## Image 
### Up lode image
**_URL_**:\
**POST**
> http://localhost:3000/api/img/{fileName}

**_body_**:\
1. Go to Body in POSTMAN 
2. Chose form-data 
3. Chose file as a type 
4. the Key must be the name of Environment
5. in value put the image 

**_response_**:\
`{
    "message": "File uploaded successfully"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/7363f725-1481-4a57-9623-1e4795f8c7cc)


***

### Get image
**_URL_**:\
**GET**
> http://localhost:3000/api/img/list/{fileName}

**_response_**:\
`[
    "files/AirQuality/AirQuality1.png",
    "files/AirQuality/AirQuality2.jpeg"
]`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/bd9914ee-5bf3-41ef-ba66-68089ae6855a)




***

### Delete image
**_URL_**:\
**Delete**
> http://localhost:3000/api/environment/{fileName}/{imageName}


**_response_**:\
`{
    "message": "File deleted successfully"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/9f865ccd-f98d-48b7-ade0-df7db62099b9)

