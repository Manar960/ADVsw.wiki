# Educational Resources

# Description
Offer educational resources, articles, and guides on environmental topics to raise awareness and educate users on sustainable practices.

# APIs
**Routes APIs**
| URL | Method | Description |
|----------|----------|----------|
| `/api/resources/` | `Get` | Get all available educational resources in our system |
| `/api/resources/search` | `Get` | Search to find an educational resource, whether using the `title`, `author_name` or `publication_date`, returns all matching educational resource. |
| `/api/resources/` | `Post` | Creating educational resources for authorized users |
| `/api/resources/:Id` | `Put` | Edit educational resources by `<Id>` |
| `/api/resources/:Id` | `Delete` | Delete an educational resource by its `<Id>` |


# Testing

1- ![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/resources-blue) 

![](https://github.com/Manar960/ADVsw/blob/main/images/1.png?raw=true)

![GET Status](https://img.shields.io/badge/GET-http%3A%2F%2Flocalhost%3A3000%2Fapi%2Fresources%2Fsearch%3Ftitle%3DIntroduction%2520to%2520Environmental%2520Science-gray)

![](https://github.com/Manar960/ADVsw/blob/main/images/2.png?raw=true)

3- ![POST Status](https://img.shields.io/badge/POST-http://localhost:3000/api/resources/7-blue)

![](https://github.com/Manar960/ADVsw/blob/main/images/3.png?raw=true)

4- ![PUT Status](https://img.shields.io/badge/PUT-http://localhost:3000/api/resources/7-green)

![](https://github.com/Manar960/ADVsw/blob/main/images/4.png?raw=true)

![DELETE Status](https://img.shields.io/badge/DELETE%20-http%3A%2F%2Flocalhost%3A3000%2Fapi%2Fresources%2F7-red)

![](https://github.com/Manar960/ADVsw/blob/main/images/5.png?raw=true)

