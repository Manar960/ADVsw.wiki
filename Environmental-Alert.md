# Environmental Alert
# Description
The notifications are checked in three scenarios:
> 1. When setting a value for a new alert, we check if the threshold value is less than the current value. If it is, we send a notification.
> 2. After updating the threshold, we compare the new threshold with the current value for the environment. If it's less, we send a notification.
> 3. When updating the current value, it checks all users who have set alerts for this environment. If the current value for the user who made the update is less, a notification is sent.
# APIs
**Routes APIs**
| URL | Method | Description |
|----------|----------|----------|
| `/api/alerts/{userid}/alerts?{environment_id}&{threshold}` | `Post` |  add user alert|
| `/api/alerts/{userid}/alerts/{environment_id}` | `Put` | update threshold in user alert|
| `/api/alerts/environment/{id}` | `Put` |update current value|
| `/api/alerts/{userid}/alerts/{environment_id}` | `Delete` | delete alert|

# Testing
_`POST-http://localhost:3000/api/alerts/8/alerts?environment_id=1&threshold=10`_
![image](https://github.com/Manar960/ADVsw/assets/93814390/66955f45-0d78-4e83-befd-f1239d4b55cf)
![image](https://github.com/Manar960/ADVsw/assets/93814390/51a12a17-ae1e-4c3c-8d35-a896c98c8813)


***
![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/alerts/8/alerts/1-green)
![image](https://github.com/Manar960/ADVsw/assets/93814390/e9b1985f-9ef9-41d8-861f-42d59319dac2)
![image](https://github.com/Manar960/ADVsw/assets/93814390/50adb990-7e28-4c2c-b49d-b7b3488de918)

***

![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/alerts/environment/2-green)
![image](https://github.com/Manar960/ADVsw/assets/93814390/0480d273-e215-41a9-bc1f-392d4cce5aef)
![image](https://github.com/Manar960/ADVsw/assets/93814390/9d509905-3053-45a0-9094-54e7bc32209b)

***
![DELETE Status](https://img.shields.io/badge/DELETE-http://localhost:3000/api/alerts/8/alerts/1-red)
![image](https://github.com/Manar960/ADVsw/assets/93814390/9e5e5a6f-fdb6-49f7-b3d0-af83525a87b2)
