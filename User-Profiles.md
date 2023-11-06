# User Profiles

## Description
This feature is responsible for registering user data including **UserID**, **Username**, **Email**, **location**, and **interests**. It also allows users to delete their data if they wish, as well as the ability to edit their information or query other users.

## Operating Procedure
The URL for each feature, the request body, and the corresponding response will be explained.

***

### Create a user profile
**_URL_**:\
**POST**
> http://localhost:3000/api/users

**_body_**:\
`{
    "UserID": 5,
    "Username" : "Noor Ahmed",
    "Email" : "Noor@gamil.com",
    "location" : "Nablus",
    "interests" : "wither"
}`

**_response_**:\
`{
    "message": "User profile created"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/46545fff-6d7d-4faf-b03a-0711d37973bd)


***

### Get a user's profile by ID
**_URL_**:\
**GET**
> http://localhost:3000/api/users/{UserID}

**_response_**:\
`{
    "UserID": 5,
    "Username": "Noor Ahmed",
    "Email": "Noor@gamil.com",
    "location": "Nablus",
    "interests": "wither"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/334f71c8-4d5c-4bb8-a07d-b69ad996da70)


***
### Get a user's profile by interests OR location
**_URL_**:\
**GET**
> http://localhost:3000/api/users/search?interests={interests}&location={location}

**_response_**:\
`{
    "UserID": 5,
    "Username": "Noor Ahmed",
    "Email": "Noor@gamil.com",
    "location": "Nablus",
    "interests": "wither"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/9677df0b-7556-431d-bbb2-1e8ae528912f)

***
### Update a user's profile by ID
**_URL_**:\
**PUT**
> http://localhost:3000/api/users/{UserID}


**_body_**:\
`{
        "UserID": 5,
        "Username": "Noor Ahmed",
        "Email": "NooraH@gamil.com",
        "location": "Nablus",
        "interests": "wither"
    }
`

**_response_**:\
`{
    "message": "User profile updated"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/ab3e2e18-4180-4894-a6ee-d2691c100f83)

### DELETE a user's profile by ID
**_URL_**:\
**DELETE**
> http://localhost:3000/api/users/{UserID}


**_response_**:\
`{
    "message": "done"
}`

**_image_**:\
![image](https://github.com/Manar960/ADVsw/assets/93814390/9f3732f3-8737-47a4-b514-0650402694b6)

