# Score
# Description
In this section, the user's score is modified by _adding 1_ if they add new data, and _subtracting 1_ if a report is submitted based on the data they added. 
* If the user's score is less than 50 **(s<50)**, they are in the **Bronze** level. 
* If it's between 50 and 99 **(50<s<99)** , they are in the **Silver** level. 
* If it's 100 or higher **(100 < s)**, they are in the **Gold** level
# APIs
**Routes APIs**
| URL | Method | Description |
|----------|----------|----------|
| `/api/environment/updateScore/{userid}` | `Put` | update score by <`ID` >|
| `/api/environment/{userid}/reportFake` | `Put` | update fake report (-1) by <`ID` >|
# Testing
![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/environment/updateScore/8-green)
![image](https://github.com/Manar960/ADVsw/assets/93814390/454b0aa5-c16d-4724-915f-8f8163b0ee7e)

***
![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/environment/2/reportFake-green)
![image](https://github.com/Manar960/ADVsw/assets/93814390/41375a4d-2798-4f00-8343-f362f41f5784)
