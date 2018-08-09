# Registration and Login
The logic behind Registration and Login is split into Razor Pages and Razor Views, respectively.

(Note: The Razor pages folder is called **Accounts** while the Controller for views is called **Account**)

## Registration 
Registration is under Pages folder, Accounts folder and handled according to each page. 

### Data Flow
> When a veteran or lawyer clicks on one of the three register buttons on `Home > Index`, they are sent to `/URL/Accounts/Register` using Razor Pages. `OnGet` the `Register.cshtml.cs` will render the `Register.cshtml`, where the user is presented with a form. `OnPost` a new user is created using the inputted information and a confirmation email is sent to the user with the userID, EmailConfirmationToken, and SelectedUserType. Once confirmed, if the SelectedUserType was Veteran, the user is redirected to `Accounts/EmailConfirmed`. If it was a Lawyer, the user is redirected to `Accounts/EmailConfirmation`where they are presented with another form to confirm their lawyer credentials. After successful input, the user is redirected to `Accounts/EmailConfirmed`.

### Register.cshtml.cs
> `OnGet()` - instantiates a new SelectList with a Veteran or Lawyer option and returns the Page.
> `OnPostAsync()` - If the ModelState is not valid return the Page. Else, assign the UserName as the inputted Email and create a new user. If successful, generates a EmailConfirmationToken that will be included in the verify link attahed to the confirmation email. The verify link will also include the newly created UserID and SelectedUserType.
The email is then constructed and sent with IEmailSender, a dependency injection for SendGrid API. If the email was successfully sent, redirects the page to `EmailVerificationSent` page.

### EmailConfirmed.cshtml.cs
> `OnGet(string id, string code, string SelectedUserType)` - 

## Login
Login is handled in the AccountController in the Controllers folder with appropriate views within the Views folder. 
