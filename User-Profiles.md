# User Profiles
# Description
This feature is responsible for registering user data including **UserID**, **Username**, **Email**, **location**, and **interests**. It also allows users to delete their data if they wish, as well as the ability to edit their information or query other users.
> The email should follow a specific format that the user must enter within the designated form.

> The password must consist of at least 8 characters, including one uppercase letter, and it should contain symbols and numbers.

> We rely on session variables in our project to ensure user permissions
# APIs
**Routes APIs**
| URL | Method | Description |
|----------|----------|----------|
| `/api/users/` | `Post` |  Create a new user|
| `/api/login/` | `Post` |  Create a new user|
| `/api/users/{UserID}` | `Get` | Get a user's profile by `<ID>` |
| `/api/users/search?interests={interests}&location={location}` | `Get` | Get a user's profile by `<interests OR location>` |
| `/api/users/{UserID}` | `Put` | Update a user's profile by <`ID` >|
| `/api/users/{UserID}` | `Delete` | DELETE a user's profile by <`ID` >|

# Testing
![POST Status](https://img.shields.io/badge/POST-http://localhost:3000/api/users-blue) 

![image](https://github.com/Manar960/ADVsw/assets/93814390/46545fff-6d7d-4faf-b03a-0711d37973bd)

***
![POST Status](https://img.shields.io/badge/POST-http://localhost:3000/api/users/login-blue) 
![image](https://github.com/Manar960/ADVsw/assets/93814390/4a40e783-9fdd-49ab-a513-3f14bba596b7)

***


![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/users/5-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/334f71c8-4d5c-4bb8-a07d-b69ad996da70)

***
<`http://localhost:3000/api/users/search?interests=wither&location=Nablus`>
![image](https://github.com/Manar960/ADVsw/assets/93814390/9677df0b-7556-431d-bbb2-1e8ae528912f)

***

![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/users/5-green)
![image](https://github.com/Manar960/ADVsw/assets/93814390/ab3e2e18-4180-4894-a6ee-d2691c100f83)

***
![DELETE Status](https://img.shields.io/badge/DELETE-http://localhost:3000/api/users/5-red)
![image](https://github.com/Manar960/ADVsw/assets/93814390/9f3732f3-8737-47a4-b514-0650402694b6)