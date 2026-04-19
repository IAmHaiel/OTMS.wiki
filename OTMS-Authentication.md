# JSON Web Tokens Authentication
**Written by**: Reveche, John Angelo Mikhail (Developer of OTMS)<br /><br />

OTMS uses JWT (JSON Web Tokens) to authenticate and authorize/secure the API endpoints to avoid unauthorized access.<br /><br />

Use [JSON Web Tokens - jwt.io](https://www.jwt.io/) for testing the generated Token.<br /><br />

This chapter includes how the JWT is built within the system of OTMS, it tackles how is it used, how to implement it, and how do we integrate with one another when using this as the Authentication/Authorization.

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

### CreateTokenResponse Async
This is used for creating the AccessTokens for authorization and the RefreshTokens for requesting an Access Token once it expires.
```
 private async Task<TokenResponseDTO> CreateTokenResponse(User user)
 {
     return new TokenResponseDTO
     {
         AccessToken = CreateToken(user),
         RefreshToken = await GenerateAndSaveRefreshTokenAsync(user)
     };
 }
```
We can obtain the `AccessToken` through the method `CreateToken(user)` and `RefreshToken` from the method that generates a `RefreshToken` and saves it to the user's database.


### RegisterAsync

```
public async Task<User?> RegisterAsync(UserDTO request)
{
    if(await context.Users.AnyAsync(u => u.Username == request.Username))
    {
        return null;
    }

    var user = new User();
    var hashedPassword = new PasswordHasher<User>()
        .HashPassword(user, request.PasswordHash);

    user.Username = request.Username;
    user.PasswordHash = hashedPassword;

    context.Users.Add(user);
    await context.SaveChangesAsync();

    return user;
}
```

This first checks if there is an existing `Username`, because if there is, we shouldn't make something similar to it.<br /><br />
Once it is cleared, a `user object` will be created and the password that was requested from registering the account will be hashed, both will be stored in the `user object` and it will be saved inside of the database then return it back to the requesting body.

### RefreshTokensAsync
```
public async Task<TokenResponseDTO?> RefreshTokensAsync(RefreshTokenRequestDTO request)
{
    var user = await ValidateRefreshTokenAsync(request.UserId, request.RefreshToken);

    if (user is null)
        return null;

    return await CreateTokenResponse(user);
}
```

A `user object` will be initialized and it will use the `ValidateRefreshTokenAsync` and pass on the requested data to there, if the `user` returns null then it will return null or else it will return the `CreateTokenResponse(user)`.


### ValidateRefreshTokensAsync
```
private async Task<User?> ValidateRefreshTokenAsync(Guid userId, string refreshToken)
{
    var user = await context.Users.FindAsync(userId);

    if (user is null || user.RefreshToken != refreshToken || user.RefreshTokenExpiryDate <= DateTime.UtcNow)
    {
        return null;
    }

    return user;
}
```

This will initialize the user object and find the user based on the userId, it will check the following conditions to return null:
* User is null
* User's Refresh Token is not the same as the refreshToken of the request.
* User's Refresh Token's date expired.

else it will return the user.


### GenerateRefreshTokens
```
private string GenerateRefreshToken()
{
    var randomNumber = new byte[32];
    using var rng = RandomNumberGenerator.Create();
    rng.GetBytes(randomNumber);
    return Convert.ToBase64String(randomNumber);
}
```

This is a helper method which will generate a random string that will serves as the `Refresh Token`, it will do that by generating a random number and converting it to Base64 String.



### GenerateAndSaveRefreshTokensAsync
```
  private async Task<string> GenerateAndSaveRefreshTokenAsync(User user)
  {
      var refreshToken = GenerateRefreshToken();
      user.RefreshToken = refreshToken;
      user.RefreshTokenExpiryDate = DateTime.UtcNow.AddDays(7);
      await context.SaveChangesAsync();
      return refreshToken;
  }
```

This is different from the GenerateRefreshToken because this is a helper function within the Service which will save the `Refresh Token` to the authenticated user's database. The `refreshToken` will be saved on the user parameter, along with other details such as the expiry date then save it to the database then return the refreshToken back to the requesting body.

### CreateToken
```
private string CreateToken(User user)
{
    var claims = new List<Claim>
    {
        new Claim(ClaimTypes.Name, user.Username),
        new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
        new Claim(ClaimTypes.Role, user.Role)
    };

    //Signing Key
    var key = new SymmetricSecurityKey(
        Encoding.UTF8.GetBytes(configuration.GetValue<string>("AppSettings:Token")!));

    // Signing Credentials
    var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha512);

    // Descriptor that describes the JSON WEB TOKEN
    var tokenDescriptor = new JwtSecurityToken(
        issuer: configuration.GetValue<string>("AppSettings:Issuer"),
        audience: configuration.GetValue<string>("AppSettings:Audience"),
        claims: claims,
        expires: DateTime.UtcNow.AddDays(1),
        signingCredentials: creds
        );

    return new JwtSecurityTokenHandler().WriteToken(tokenDescriptor);
}
```

This one works by creating the `Access Token`, it will first create the claims which will basically create the Access Token based on the user's credentials such as the `username`, `id`, and the `role`.<br /><br />
Next, will be the Signing Key which signs the token so that it can be verified if it is not been tampered, and it shouldn't be null also. <br /><br />
The Signing Credentials is the `secret key` that was created in the `appsettings.json`, it contains the hashing algorithm that is used for signing the token and this makes the token tamper-proof.<br /><br />
The `tokenDescriptor` is used for creating the `Access Token`, this will build the actual Json Web Token and each part of these matters:
* issuer - Which is who created the token (app or the server itself)
* audience - Who the token is inteded for (this is usually for the API or the users)
* claims - The data inside of the token which includes the `id`, `username`, `roles` as defined above.
* expires - The token expiration.
* signingCredentials - Which uses the secret key defined in `appsettings.json` to sign the token.

After building the JWT, it will convert the token object into a `compact string` which is sent to the client.<br /><br />
Example: `eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...`