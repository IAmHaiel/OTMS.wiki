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
        public DateTime? RefreshTokenExpiryDate { get; set; }
    }
}
```

**Guid** generates a random ID as the primary key for the User.
`public Guid Id { get; set; }`