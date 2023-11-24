# Comment
# Description
The user can leave a comment on any bot present in the system
# APIs
**Routes APIs**
| URL | Method | Description |
|----------|----------|----------|
| `/api/comm/` | `Post` |  Create a new Comment|
| `/api/comm/{commentid}` | `Get` | Get comment by `<ID>` |
| `/api/comm/comments/user/{username}` | `Get` | Get comment by `<userName>` |
| `/api/comm/comments/report/{reportid}` | `Get` | Get comment by `<reportid>` |
| `/api/comm/{commentid}` | `Put` | Update comment by <`ID` >|
| `/api/comm/{commentid}` | `Delete` | DELETE comment by <`ID` >|

# Testing
![POST Status](https://img.shields.io/badge/POST-http://localhost:3000/api/comm-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/73e75519-78a1-4e6d-b8d0-f3e80dc3b34c)

***
![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/comm/3-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/34711f52-c952-4a5b-b617-ae027ed29acf)

***
![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/comm/comments/user/batool-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/a952f0a2-6ae9-42e4-8e74-abe0699b036c)

***
![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/comm/comments/report/2-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/b9dba53b-df27-476e-92da-1cce1063a858)

***
![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/comm/3-green)
![image](https://github.com/Manar960/ADVsw/assets/93814390/3d51b2cb-88ab-499b-940e-265579bd96f4)

***
![DELETE Status](https://img.shields.io/badge/DELETE-http://localhost:3000/api/comm/3-red)
![image](https://github.com/Manar960/ADVsw/assets/93814390/6bb7d92d-7aa8-4614-95cc-ae88a37eb9be)

