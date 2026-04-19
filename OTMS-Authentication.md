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

## Authorize Button in Swagger
This only enables the Authorize Button on the Swagger so that we can Authorize the logged in user and test out the Security of the APIs.
```
// Authorize Button
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new Microsoft.OpenApi.Models.OpenApiInfo { Title = "OTMS API", Version = "v1" });

    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = SecuritySchemeType.Http,
        Scheme = "Bearer",
        BearerFormat = "JWT",
        In = ParameterLocation.Header,
        Description = "JWT Authorization header using the Bearer scheme. Example: \"Authorization: Bearer {token}\""
    });

    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
});
```

## Database Context
For adding database context so that we can use it with our EFCore, we will use this line.
```
builder.Services.AddDbContext<AppDbContext>(options => options.UseSqlServer(builder.Configuration.GetConnectionString("UserDatabase")));
```
Remember that the "UserDatabase" is the exact name that was located in the appsettings.json. Always match these to make sure nothing goes wrong.<br /><br />

## Securing API Endpoints
This is how we secure the API Endpoints, after marking the API Endpoint with [Authorize], this is what's happening behind the scenes, we are adding Authentication and adding JWT Bearer where we validate the Access Token wherein the passed parameters should validate the legitimacy of the Issuer and the Audience by searching it in the appsettings.json, validating the Lifetime of the Access Token, and also the length of the Token or SigningKey.
```
// Authorize / Securing Endpoints
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidIssuer = builder.Configuration["AppSettings:Issuer"],
        ValidateAudience = true,
        ValidAudience = builder.Configuration["AppSettings:Audience"],
        ValidateLifetime = true,
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(builder.Configuration["AppSettings:Token"]!)),
        ValidateIssuerSigningKey = true
    };
});
```

## Interfaces and Services
This is how we add the Interfaces for the Services, this is the best practice for scalability of the codes while also implementing the core principles of Object-Oriented Programming (Abstraction)
```
builder.Services.AddScoped<IAuthService, AuthService>();
```


## Use Authentication and Authorization
This both are required for making sure that the program uses both Authentication and Authorization.
```
app.UseAuthentication();
app.UseAuthorization();
```


# Database Context
The Database Context converts the Entities that the developers made to a format that is suitable for the Database, in this case, the one that MSSQL uses.

```
using Authentication.Entities;
using Microsoft.EntityFrameworkCore;

namespace Authentication.Data
{
    public class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
    {
        public DbSet<User> Users { get; set; }


    }
}
```

It is important to take note here that the DbSet<User> comes from the Entity User, it will use that for navigating or even tracking the data in relevant to the headers/columns.

# Services
Services are used for implementing the logic and functionality of the program, which in this case, the Authentication of the user or the logic of JWT.
## Interface
Interfaces are an abstract form of the methods that the Services will inherit for full functionality, it provides flexibility and scalability.

```
using Authentication.Entities;
using Authentication.Entities.Models;

namespace Authentication.Services
{
    public interface IAuthService
    {
        Task<User?> RegisterAsync(UserDTO request);
        Task<TokenResponseDTO?> LoginAsync(UserDTO request);
        Task<TokenResponseDTO?> RefreshTokensAsync(RefreshTokenRequestDTO request);
    }
}
```

Async are usually named in the methods if we are going to use Database functionalities such as saving to it.

## Service
Services are the implementation of the abstracted methods from the interfaces, the interface will be the "bridge" from the request towards the functionality. This part will be divided by methods.

### Main Method
This is the first thing that you will see on top, you will see that the AuthService inherited the Database Context and the IConfiguration which will be used for JWT and also this class implements the IAuthService.

```
public class AuthService(AppDbContext context, IConfiguration configuration) : IAuthService
{
}
```

### LoginAsync
This is an Async Task which uses the UserDTO as the request for the API.
```
public async Task<TokenResponseDTO?> LoginAsync(UserDTO request)
{
    var user = await context.Users.FirstOrDefaultAsync(u => u.Username == request.Username);

    if (user is null)
    {
        return null;
    }
    if (new PasswordHasher<User>().VerifyHashedPassword(user, user.PasswordHash, request.PasswordHash) == PasswordVerificationResult.Failed)
    {
        return null;
    }

    return await CreateTokenResponse(user);
}
```
We can observe here that the `var user` finds if there is an existing user by the username, if there is none it will return null.<br /><br />
After that we will use the PasswordHasher class to verify the hashed password that was stored inside of the database and check if the `user.PasswordHash` (the one that is current) is same as the `request.PasswordHash` (the one that is stored in the database) and if it is failed then return null.<br /><br />
Then, it will return the `CreateTokenResponse(user)` which is an async (because a database is involved) helper method that will return the `AccessToken` and the `RefreshToken` (one will be saved in the database).