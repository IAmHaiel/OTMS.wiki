# JSON Web Tokens Authentication
OTMS uses JWT (JSON Web Tokens) to authenticate and authorize/secure the API endpoints to avoid unauthorized access.

Work in Progress.

# User Entity

Directory:<br />Entities > User.cs

```
namespace Authentication.Entities
{
    public class User
    {
        public string Username { get; set; } = string.Empty;
        public string PasswordHash { get; set; } = string.Empty;
    }
}
```
<br />
User.cs will be used to track down the user records and will be stored in the database.



# Data Transfer Objects

Directory:<br />Entities > Models > UserDTO.cs

```
namespace Authentication.Entities.Models
{
    public class UserDTO
    {
        public string Username { get; set; } = string.Empty;
        public string PasswordHash { get; set; } = string.Empty;
    }
}
```

# Authentication Controller

Work in Progress.

# Password Hashing

Work in Progress.

# Login Endpoint

Work in Progress.

# Generating JWT Tokens

Work in Progress.

# Entity Framework Core and Database Context

Work in Progress.

# Code-First Migrations

Work in Progress.

# AuthService and IAuthService

Work in Progress.

# Secure Endpoints with [Authorize]

Work in Progress.

# Adding Roles to Endpoint Access

Work in Progress.

# Refresh Tokens

Work in Progress.

# Refresh Token Endpoint

Work in Progress.
