# JSON Web Tokens Authentication
OTMS uses JWT (JSON Web Tokens) to authenticate and authorize/secure the API endpoints to avoid unauthorized access.

Work in Progress.

# User Entity Model
Directory: [Entities] > User.cs <br />

**User.cs** will be used as the entity/table for the database; this project uses Entity Framework Core to implement database functionalities.

```
namespace Authentication.Entities
{
    public class User
    {
        public Guid Id { get; set; }
        public string Username { get; set; } = string.Empty;
        public string PasswordHash { get; set; } = string.Empty;
        public string Role { get; set; } = string.Empty;
        public string? RefreshToken { get; set; }
        public DateTime? RefreshTokenExpiryTime { get; set; }
    }
}
```

**Guid** generates a random ID as the primary key for the User.<br /> `public Guid Id { get; set; }`<br /><br />
**Username** will be used as an option for logging in.<br /> `public string Username { get; set; } = string.Empty;`<br /><br />
**PasswordHash** will be the password for the account.<br /> `public string PasswordHash { get; set; } = string.Empty;`<br /><br />
**Role** will be the Role of the account. Such as: Super Admin, Admin, User.<br /> `public string Role { get; set; } = string.Empty;`<br /><br />
**RefreshToken** is a randomized string that will be used for refreshing the access token once it expires, so that the account can request for a new one for authorization.<br /> `public string? RefreshToken { get; set; }`<br /><br />
**RefreshTokenExpiryTime** is the exact DateTime of when the Refresh Token will expire.<br /> `public DateTime? RefreshTokenExpiryTime { get; set; }`<br /><br />

# Data Transfer Objects
Generally used for mapping the data values that will be stored and fetched from the database, this can be also used for the format of requesting data in APIs.

This is used for requesting user login data from the API.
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

This is used for requesting refresh tokens for the user to get a new access token which will be used for Authorization.
```
namespace Authentication.Entities.Models
{
    public class RefreshTokenRequestDTO
    {
        public Guid UserId { get; set; }
        public required string RefreshToken { get; set; }
    }
}
```

This is used for getting the AccessToken and the RefreshToken at the same time once the user logged in successfully.
```
namespace Authentication.Entities.Models
{
    public class TokenResponseDTO
    {
        public required string AccessToken { get; set; }
        public required string RefreshToken { get; set; }
    }
}
```

# appsettings.json

This is where the configuration of the Database and the JWT will be located.
```
{
  "ConnectionStrings": {
    "UserDatabase": "Server=localhost\\SQLEXPRESS;Database=UserDb;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "AppSettings": {
    "Token": "MySuperSecureAndRandomKeyThatLooksJustAwesomeAndNeedsToBeVeryVeryLong!!!111oneeleven",
    "Issuer": "OperationalTaskManagementSystem",
    "Audience": "OperationalTeamMembers"
  }
}
```

**ConnectionStrings** is where we are linking our database from our system.<br />
While the **AppSettings** that contains the Token, Issuer, and Audience sets the configuration for the Token length, who is the Issuer and the Audience.



# Program.cs

This part contains editing the Swagger Docs for Authorization, adding Database Contexts, Adding Authorization (Securing API Endpoints), adding Scopes for Interfaces, and adding UseAuthentication and UseAuthorization.