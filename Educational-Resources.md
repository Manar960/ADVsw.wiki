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

1- <`Get`> `http://localhost:3000/api/resources` 

![](https://github.com/Manar960/ADVsw/blob/main/images/1.png?raw=true)

2- <`Get`> `http://localhost:3000/api/resources/searc?title=Introduction%20to%20Environmental%20Science`

![](https://github.com/Manar960/ADVsw/blob/main/images/2.png?raw=true)

3- <`Post`> `http://localhost:3000/api/resources`

![](https://github.com/Manar960/ADVsw/blob/main/images/3.png?raw=true)

4- <`Put`> `http://localhost:3000/api/resources/7`

![](https://github.com/Manar960/ADVsw/blob/main/images/4.png?raw=true)

5- <`Delete`> `http://localhost:3000/api/resources/7`

![](https://github.com/Manar960/ADVsw/blob/main/images/5.png?raw=true)

