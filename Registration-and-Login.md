# Registration and Login
The logic behind Registration and Login is split into Razor Pages and Razor Views, respectively.

(Note: The Razor pages folder is called **Accounts** while the Controller for views is called **Account**)

## Registration 
Registration is under Pages > Accounts folder and handled according to each page. 

### Overview
> When a Veteran or Lawyer clicks on one of the three register links, they are sent to the `/Accounts/Register` which takes them to a form to enter their personal information. After the form has been completed, a confirmation email with a link to `/Accounts/EmailConfirmation` is sent to the given email address. Once the user clicks on the link, it creates a user, assigns them claims and a Veteran role if the user previously chosen so. After everything runs successfully, they are redirected to `/Accounts/EmailConfirmed`. If the user selected to be a Lawyer, they are redirected to `/Accounts/LawyerVerification` to verify their credentials against MYWSBA website. If successful returns to `/Accounts/EmailConfirmed`.

### Register.cshtml.cs
> `OnGet()` - Creates a new SelectList() with Veteran or Lawyer option. Returns the Page().

> `OnPost()` - Assigns the new user's user name as the email since the UserName Property in ApplicationUser cannot be null. Creates a new user using UserManager with the entered email and password. If the creation succeeded, begins creating the confirmation email.
```c#
string code = await _userManager.GenerateEmailConfirmationTokenAsync(NewUser);
string verifyLink = Url.Page("/Accounts/EmailConfirmation", "OnGet", new { id = NewUser.Id, code, SelectedUserType }, "https", HttpContext.Request.Host.Value);
string verifyButton = $"<a href='{verifyLink}' style='background-color: #117171; color: white; padding: 14px 25px; text-align: center; text-decoration: none; display: inline-block;'>Verify Account</a>";
string subject = "Verify Your Veteran Will Clinic Account";
string htmlContent = $"<h3>Veteran Will Clinic</h3><h4>Please verify your account by clicking the button below:</h4><br/>{verifyButton}";
string plainTextContent = $"Please copy and paste the following link into your browser's address bar: {verifyLink}";
```
> Email content, button is created along side the `EmailConfirmationToken` that will be included within the `verifyLink` that also includes the user's `ID` and `SelectedUsertype` which can be either Veteran or Lawyer.
```c#
if (await _emailSender.SendEmailAsync(NewUser.Email, subject, htmlContent, plainTextContent))
{
     return RedirectToPage("./EmailVerificationSent");
}
```
> If the email is sent correctly, redirects the page. If an error occurs it can either send a 500 or 503 error depending on where the exception occurred. 

### EmailConfirmation.cshtml.cs
Note: This page does not have a front facing page, but acts more like a controllers to redirect the user to the correct destination for the complete registering process. Please refactor or ignore the cshtml file content.

> `OnGet(string id, string code, string SelectedUserType)` - The inputs for this method is taken from the query within the URL that was attached to the confirmation email. It first checks the `code`, which is the `EmailConfirmationToken`.
```c#
if (!string.IsNullOrWhiteSpace(code) && (await _userManager.ConfirmEmailAsync(user, code)).Succeeded)
        user.EmailConfirmed = true;
        await _userManager.UpdateAsync(user);
```
> If the `code` is valid, the ApplicationUser's EmailConfirmed is set to true. It then checks for the validity of the ModelState. If accepted it adds the `name` and `userEmail` claims for the user. 
```c#
string fullname = $"{user.FirstName} {user.MiddleInitial} {user.LastName}";
Claim name = new Claim(ClaimTypes.Name, fullname, ClaimValueTypes.String);
Claim userEmail = new Claim(ClaimTypes.Email, user.Email, ClaimValueTypes.String);
List<Claim> claims = new List<Claim> { name, userEmail };
await _userManager.AddClaimsAsync(user, claims);
```
> Afterwards, it checks the `SelectedUserType` if it is `Lawyer`, the page is redirected to `/Accounts/LawyerVerification`. If the selected type was Veteran, a Veteran role is applied to the user, and a new Veteran object is created and saved into the Veterans Table. The page is redirected to `/Accounts/EmailConfirmed`. 

### LawyerVerification.cshtml.cs
> `OnGet()` - Returns the Page with a form

> `OnPostAsync()` - tries to find a user using the re-entered email. If the user is null or the ModelState is not valid, the web scrapper fails to identify, or the email has not been confirmed it will return the page again. Else, the user is given the `Lawyer` role and a new Lawyer object is instantiated with the entered information and saved to the Lawyers table.
```c#
if (await _verificationService.IsValidLawyerAsync(BarNumber, Email) && user.EmailConfirmed)
```
> This if statement must return true in order for the role to be assigned. For more information on the LawyerVerificationService refer [here](https://github.com/Will-Clinic/WA-Will-Clinic/wiki/ILawyerVerificationService). If the Lawyer was successfully saved, redirects the page to `/Accounts/EmailConfirmed`.

### EmailConfirmed.cshtml
Note: This only has a front facing page, and does not have logic behind it
> A page with a login anchor tag. This page is redirected to when the Lawyer or the Veteran has successfully been added as roles to the user. 

### EmailVerificationSent.cshtml
Note: This only has a front facing page, and does not have logic behind it
> A page to let the user know an email have been sent. The confirmation email is necessary to access all of the functionality of the application.

## Login
Note: There are Actions within this Controller that has not been fully implemented. 
> Login is handled in the AccountController in the Controllers folder with appropriate views within the Views folder.

### Login Action
> `public async Task<IActionResult> Login(string returnUrl = null)` - The HTTPGET, returns the view.

> `public async Task<IActionResult> Login(LoginViewModel model, string returnUrl = null)` - The HTTPPOST, intakes the LoginViewModel that was filled by the user. With appropriate information, logs the user in.

### Logout
> Signs the user out.

The following actions are implemented but never called within the application.
### LoginWith2fs
### LoginWithRecoveryCode
### Lockout
### ExternalLogin
### ExternalLoginCallback
### ExternalLoginConfirmation
### ForgotPassword
### ForgotPasswordConfirmation
### Reset Password
### ResetPasswordConfirmation
### AccessDenied