@*Razor page for creating or editing a user profile*@

@page "/CreateProfile"

@page "/CreateProfile/{id:int}"

@using DatingApp.Models

@using DatingApp.Pages

@using DatingApp.Repository

@inject NavigationManager NM

@inject UserProfile UserProfile

@inject UserRepository repo

@inject IJSRuntime JSRun

<h3>CreateProfile</h3>

<EditForm Model="@UserProfile" OnValidSubmit="SaveProfile">
    <DataAnnotationsValidator/>
    <ValidationSummary/>
    
    <div class="from-group">
        <label for="Username">account user id:</label>
        <label> @UserProfile.UserId</label>
    </div>
    <div class="from-group">
        <label for="Username">User name:</label>
        <InputText @bind-Value="UserProfile.Username" class="from-control" placeholder="User name"></InputText>
    </div>
    <div class="from-group">
        <label for="Firstname">Firstname:</label>
        <InputText @bind-Value="UserProfile.Firstname" class="form-control" placeholder="Firstname"></InputText>
    </div>
    <div class="from-group">
        <label for="Middlename">Middlename:</label>
        <InputText @bind-Value="UserProfile.Middlename" class="form-control" placeholder="Middlename"></InputText>
    </div>
    <div class="from-group">
        <label for="Lastname">Lastname:</label>
        <InputText @bind-Value="UserProfile.Lastname" class="form-control" placeholder="Lastname"></InputText>
    </div>
    <div class="from-group">
        <label for="Brithdate">Brithdate:</label>
        <InputDate @bind-Value="UserProfile.Brithdate" class="form-control" placeholder="Date of Birth"></InputDate>
    </div>

    <div class="from-group">
        <label for="Height">Height:</label>
        <InputText @bind-Value="UserProfile.Height" class="form-control" placeholder="Height"></InputText>
    </div>

    <div class="form-group">
        <label for="Aboutme">About me:</label>
        <InputText @bind-Value="UserProfile.Aboutme" class="form-control" placeholder="who are you"></InputText>
    </div>
    <div>
        <label for="Gender" class="form-group" >Gender</label>
        <select @bind="UserProfile.Genderid" class="form-control">
            @foreach(var gender in repo.GetGenders())
            {
                <option value="@gender.GenderId">@gender.gender</option>
            }
        </select>
    </div>
    <div class="form-group">
        <label for="City">City</label>
        <select @bind="UserProfile.Cityid" class="form-control">
            @foreach(var city in repo.GetCities())
            {
                <option value="@city.Cityid">@city.city</option>
            }
        </select>
    </div>
    @if (Iseditmode)
    {
        <button @onclick="UpdateProfile">Update Profile</button>
        <button @onclick="CancelUpdate">cancel</button>
        <button @onclick="DeleteProfile">delete</button>
    }
    <button type="submit" class="btn btn-primary">Save Profile</button>
</EditForm>

@*Code block for handling CreateProfile page*@
```@code {
    [Parameter]
    public int Id{ get; set; }
    private string errorMessage = "";
    private List<City> Cities;
    private List<Gender> Genders;
    private bool Iseditmode = false;
    private void SaveProfile()
    {
        repo.SaveUserProfile(UserProfile);
        NM.NavigateTo("/Profile");
        ResetInputFields();
    }
    private void CancelUpdate()
    {
        NM.NavigateTo("/Profile");
    }
    private void UpdateProfile()
    {
        repo.UpdateUserProfile(UserProfile);
        NM.NavigateTo("/Profile");
    }
    protected override void OnParametersSet()
    {
        UserProfile.UserId = Id;
    }

    protected override void OnInitialized()
    {
        Genders = repo.GetGenders();
        Cities = repo.GetCities();
        UserProfile.UserId = Id;
        UserProfile = repo.GetUserProfile(Id);
        var uri = new Uri(NM.Uri);
        var editparam = System.Web.HttpUtility.ParseQueryString(uri.Query).Get("edit");
        Iseditmode = !string.IsNullOrEmpty(editparam) && bool.Parse(editparam);
        if(Id != 0)
        {
            UserProfile = repo.GetUserProfile(Id) ?? new UserProfile();
        }
        else
        {
            ResetInputFields();
        }
    }
    private void ResetInputFields()
    {
        UserProfile.Username = "";
        UserProfile.Firstname = "";
        UserProfile.Middlename = "";
        UserProfile.Lastname = "";
        UserProfile.Brithdate = DateTime.Now;
        UserProfile.Height = "";
        UserProfile.Aboutme = "";
        UserProfile.Genderid = 0;
        UserProfile.Cityid = 0;
    }
    private async Task<bool>Confirm(string message)
    {
        return await JSRun.InvokeAsync<bool>("confirm", message);
    }
    private async Task DeleteProfile()
    {
        var result = await Confirm("Are you sure you want to delete your profile?");
        if (result)
        {
            var DeleteAccount = await Confirm("Do you want to delete your account as well?");
            if (DeleteAccount)
            {
                repo.DeleteProfileAndAccount(UserProfile.UserId);
                NM.NavigateTo("/UserLogin");
            }
            else
            {
                repo.DeleteProfile(UserProfile.UserId);
                NM.NavigateTo("/UserLogin");
            }
        }
    }
}
```

﻿@*Razor page for displaying a user profile*@

@page "/Profile"

@using DatingApp.Models

@using DatingApp.Repository

@using DatingApp.Service

@inject NavigationManager NM

@inject UserRepository repo

@inject UserProfile UserProfile

@inject User user

@inject AuthenticationService authService

<h3>Profile</h3>

<p>Username: @UserProfile.Username</p>
<p>Fullname: @UserProfile.Fullname</p>
<p>Brithdate: @UserProfile.Brithdate.ToShortDateString()</p>
<p>Height: @UserProfile.Height</p>
<p>About me: @UserProfile.Aboutme</p>
<p>City: @repo.GetcityName(UserProfile.Cityid)</p>
<p>Gender: @repo.GetGenderName(UserProfile.Genderid)</p>

<h4>Liked profiles</h4>
@if(likedProfiles != null && likedProfiles.Any())
{
    <ul>
        @foreach(var profile in likedProfiles)
        {
            <li>@profile.Username</li>
        }
    </ul>
}
else
{
    <p>no liked profiles.</p>
}
<button @onclick="()=>NavigateToEditProfile(true)">Edit Profile</button>
<button @onclick="Logout">Logout</button>
<button @onclick=UserList>Like User Page</button>

@*Code block for handling Profile page*@

```@code{
    private List<UserProfile> likedProfiles;
    protected override void OnInitialized()
    {
        int loggedInUser = authService.LoggedInUser?.UserId ?? 0;
        UserProfile = repo.GetUserProfile(loggedInUser);
        likedProfiles = repo.GetLikedProfiles(loggedInUser);
    }
    private void NavigateToEditProfile(bool IsEditMode)
    {
        NM.NavigateTo($"/CreateProfile/{UserProfile.UserId}?edit={IsEditMode}");
    }
    private void Logout()
    {
        authService.logout();
        NM.NavigateTo("/UserLogin");
    }
    private void UserList()
    {
        NM.NavigateTo("/Userlist");
    }
}
```

﻿@*Razor page for user registration*@

@using DatingApp.Repository

@using DatingApp.Models

@inject UserRepository userRepo

@inject NavigationManager NM

@inject IConfiguration Iconfig

@inject User user

@page "/Register"

<h3>Register</h3>

<EditForm Model="@user" OnValidSubmit="RegisterUser" >
    <InputText @bind-Value="user.Username" placeholder="User name"></InputText>
    <InputText @bind-Value="user.Password1" placeholder="Password"></InputText>
    <InputText @bind-Value="user.Email" placeholder="Email"></InputText>
    <InputText @bind-Value="user.Userrole" placeholder="Userrole"></InputText>
    <button type="submit">Register</button>
</EditForm>

@*Code block for handling user registration*@

```@code {

    private void RegisterUser()
    {
        userRepo = new UserRepository(Iconfig);
        userRepo.AddAccountUser(user);
        NM.NavigateTo("/UserLogin");
        user.Username = "";
        user.Password1 = "";
        user.Email = "";
        user.Userrole = "";
    }
}
```