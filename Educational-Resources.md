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

