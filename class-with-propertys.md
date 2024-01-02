## her is my classes with my propertys from my datingapp project from H2
```csharp
﻿// City model class
namespace DatingApp.Models
{
    public class City
    {
        public int Cityid { get; set; }
        public string city { get; set; }
    }
}

﻿// Gender model class
namespace DatingApp.Models
{
    public class Gender
    {
        public int GenderId { get; set; }
        public string gender { get; set; }
    }
}

﻿// Login model class
namespace DatingApp.Models
{
    public class Login
    {
        public string Username { get; set; }
        public string Password1 { get; set; }
    }
}

﻿// User model class
namespace DatingApp.Models
{
    public class User
    {
        public int UserId { get; set; }
        public string Username { get; set; }
        public string Password1 { get; set; }
        public string Email { get; set; }
        public string Userrole { get; set; }
        public bool HasProfile { get; set; }
        public List<User> LikesReceived { get; set; }
    }
}

﻿// UserProfile model class
namespace DatingApp.Models
{
    public class UserProfile
    {
        public int Id { get; set; }
        public string Username { get; set; }
        public DateTime Brithdate { get; set; }
        public string Height { get; set; }
        public string Firstname { get; set; }
        public string? Middlename { get; set; }
        public string Lastname { get; set; }
        public string Fullname => $"{Firstname} {Middlename} {Lastname}";
        public string Aboutme { get; set; }
        public int Cityid { get; set; }
        public int Genderid { get; set; }
        public int UserId { get; set; }
    }
}
```