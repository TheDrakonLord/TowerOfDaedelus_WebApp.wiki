# TowerOfDaedalus_WebApp_Razor

<table>
<tbody>
<tr>
<td><a href="#resources">Resources</a></td>
<td><a href="#externalloginmodel">ExternalLoginModel</a></td>
</tr>
<tr>
<td><a href="#inputmodel">InputModel</a></td>
<td><a href="#loginmodel">LoginModel</a></td>
</tr>
<tr>
<td><a href="#inputmodel">InputModel</a></td>
<td><a href="#managenavpages">ManageNavPages</a></td>
</tr>
<tr>
<td><a href="#registerconfirmationmodel">RegisterConfirmationModel</a></td>
<td><a href="#registermodel">RegisterModel</a></td>
</tr>
<tr>
<td><a href="#inputmodel">InputModel</a></td>
<td><a href="#contactmodel">ContactModel</a></td>
</tr>
<tr>
<td><a href="#errormodel">ErrorModel</a></td>
<td><a href="#indexmodel">IndexModel</a></td>
</tr>
<tr>
<td><a href="#pointbuycalculatormodel">PointBuyCalculatorModel</a></td>
<td><a href="#privacymodel">PrivacyModel</a></td>
</tr>
</tbody>
</table>


## Resources

A strongly-typed resource class, for looking up localized strings, etc.

### Culture

Overrides the current thread's CurrentUICulture property for all resource lookups using this strongly typed resource class.

### customClaim

Looks up a localized string similar to DiscordRole.

### imgLobbyStatusClosed

Looks up a localized string similar to .

### imgUriBackground

Looks up a localized string similar to https://i.imgur.com/7pI8GpX.png.

### imgUriLobbyStatusClosed

Looks up a localized string similar to https://i.imgur.com/5JPb3YI.png.

### imgUriLobbyStatusOpen

Looks up a localized string similar to https://i.imgur.com/AUQA0o0.png.

### imgUriLobbyStatusPrivate

Looks up a localized string similar to https://i.imgur.com/xE6sgqo.png.

### imgUriLogoOldOnBlack

Looks up a localized string similar to https://i.imgur.com/BL8eVMI.png.

### imgUriLogoOldOnWhite

Looks up a localized string similar to https://i.imgur.com/VfB8v26.png.

### imgUriLogoOnBlack

Looks up a localized string similar to https://i.imgur.com/9G8RXNy.png.

### imgUriLogoOnWhite

Looks up a localized string similar to https://i.imgur.com/jcztLp3.png.

### ResourceManager

Returns the cached ResourceManager instance used by this class.

### RoleIdAdmin

Looks up a localized string similar to 866470088508178452.

### RoleIdAdvisor

Looks up a localized string similar to 866470007274078227.

### RoleIdAssistantGameMaster

Looks up a localized string similar to 868206804931346463.

### RoleIdClockworkSoldier

Looks up a localized string similar to 868207055620681768.

### RoleIdGameMaster

Looks up a localized string similar to 868206725268926504.

### RoleIdScholar

Looks up a localized string similar to 866469929926393866.

### RoleIdScribe

Looks up a localized string similar to 866469956677664768.

### RoleIdSpectralWatcher

Looks up a localized string similar to 868207008669630485.

### RoleIdVisitor

Looks up a localized string similar to 866470040563482656.

### targetGMChannel

Looks up a localized string similar to 953545586852888626.

### targetGuildID

Looks up a localized string similar to 866469546109173792.

### targetPublicChannel

Looks up a localized string similar to 953545490472009768.


## ExternalLoginModel

a page that assists the user in logging in through an external login provider

### Constructor(signInManager, userManager, userStore, logger, emailSender)

default constructor

| Name | Description |
| ---- | ----------- |
| signInManager | *Microsoft.AspNetCore.Identity.SignInManager{TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users}*<br>the sign in manager class used by the identity framework |
| userManager | *Microsoft.AspNetCore.Identity.UserManager{TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users}*<br>the user manager class used by the identity framework |
| userStore | *Microsoft.AspNetCore.Identity.IUserStore{TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users}*<br>the user store class used by the identity framework |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedelus_WebApp_Razor.Areas.Identity.Pages.Account.ExternalLoginModel}*<br>the logger used to log messages |
| emailSender | *Microsoft.AspNetCore.Identity.UI.Services.IEmailSender*<br>the email sender used to send emails to the user |

### ErrorMessage

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Input

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.


## InputModel

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Email

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### TowerOfDaedelus_WebApp_Razor.Areas.Identity.Pages.Account.ExternalLoginModel.OnGet

method called any time a GET request is recieved

#### Returns



### TowerOfDaedelus_WebApp_Razor.Areas.Identity.Pages.Account.ExternalLoginModel.OnGetCallbackAsync(returnUrl, remoteError)

aynchronous method to be executed any time a callback is recieved

| Name | Description |
| ---- | ----------- |
| returnUrl | *System.String*<br>the callback url to be executed |
| remoteError | *System.String*<br> |

#### Returns

a page redirect

### TowerOfDaedelus_WebApp_Razor.Areas.Identity.Pages.Account.ExternalLoginModel.OnPost(provider, returnUrl)

method called any time a POST request is recieved

| Name | Description |
| ---- | ----------- |
| provider | *System.String*<br>the login provider used |
| returnUrl | *System.String*<br>the callback url to be executed |

#### Returns

returns a new instance of ChallengeResult with the specified authentication scheme and properities

### TowerOfDaedelus_WebApp_Razor.Areas.Identity.Pages.Account.ExternalLoginModel.OnPostConfirmationAsync(returnUrl)

asynchronous method called anytime POSt request with a confirmation is recieved

| Name | Description |
| ---- | ----------- |
| returnUrl | *System.String*<br>the callback url to be executed |

#### Returns

a page redirect

### TowerOfDaedelus_WebApp_Razor.Areas.Identity.Pages.Account.ExternalLoginModel.ProviderDisplayName

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### TowerOfDaedelus_WebApp_Razor.Areas.Identity.Pages.Account.ExternalLoginModel.ReturnUrl

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.


## LoginModel

a page that assists the user in logging in to the site

### Constructor(signInManager, logger)

default constructor

| Name | Description |
| ---- | ----------- |
| signInManager | *Microsoft.AspNetCore.Identity.SignInManager{TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users}*<br>the sign in manager used by the identity framework |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedelus_WebApp.Areas.Identity.Pages.Account.LoginModel}*<br>the logger used to log messages |

### ErrorMessage

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### ExternalLogins

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Input

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.


## InputModel

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Email

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Password

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### RememberMe

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### TowerOfDaedelus_WebApp.Areas.Identity.Pages.Account.LoginModel.OnGetAsync(returnUrl)

asynchronous method called any time a GET request is recieved

| Name | Description |
| ---- | ----------- |
| returnUrl | *System.String*<br>the url to be executed on callback |

#### Returns

task completion status

### TowerOfDaedelus_WebApp.Areas.Identity.Pages.Account.LoginModel.OnPostAsync(returnUrl)

asynchronous method called any time a POST request is recieved

| Name | Description |
| ---- | ----------- |
| returnUrl | *System.String*<br>the url to be executed on callback |

#### Returns

task completion status

### TowerOfDaedelus_WebApp.Areas.Identity.Pages.Account.LoginModel.ReturnUrl

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.


## ManageNavPages

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### ChangePassword

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### ChangePasswordNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### DeletePersonalData

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### DeletePersonalDataNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### DownloadPersonalData

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### DownloadPersonalDataNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Email

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### EmailNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### ExternalLogins

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### ExternalLoginsNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Index

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### IndexNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### PageNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext,System.String)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### PersonalData

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### PersonalDataNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### TwoFactorAuthentication

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### TwoFactorAuthenticationNavClass(Microsoft.AspNetCore.Mvc.Rendering.ViewContext)

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.


## RegisterConfirmationModel

a page that is used to assist the user in confirming their email

### Constructor(userManager, sender)

default constructor

| Name | Description |
| ---- | ----------- |
| userManager | *Microsoft.AspNetCore.Identity.UserManager{Microsoft.AspNetCore.Identity.IdentityUser}*<br>the user manager class used by the identify framework |
| sender | *Microsoft.AspNetCore.Identity.UI.Services.IEmailSender*<br>the email sender to send confirmation emails to the user |

### DisplayConfirmAccountLink

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Email

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### EmailConfirmationUrl

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### OnGetAsync(email, returnUrl)

default constructor

| Name | Description |
| ---- | ----------- |
| email | *System.String*<br>the users email address |
| returnUrl | *System.String*<br>the return callback url |

#### Returns

a PageResult object that renders the page


## RegisterModel

a page that assist the user in first timer registration

### Constructor(userManager, userStore, signInManager, logger, emailSender)

default constructor

| Name | Description |
| ---- | ----------- |
| userManager | *Microsoft.AspNetCore.Identity.UserManager{Microsoft.AspNetCore.Identity.IdentityUser}*<br>the user manager class used by the identity framework |
| userStore | *Microsoft.AspNetCore.Identity.IUserStore{Microsoft.AspNetCore.Identity.IdentityUser}*<br>the user store class used by the identity framework |
| signInManager | *Microsoft.AspNetCore.Identity.SignInManager{Microsoft.AspNetCore.Identity.IdentityUser}*<br>the sign in manager class ued by the identity framework |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedelus_WebApp.Areas.Identity.Pages.Account.RegisterModel}*<br>the logger used to log messages |
| emailSender | *Microsoft.AspNetCore.Identity.UI.Services.IEmailSender*<br>the email sender used to send emails to the user |

### ExternalLogins

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Input

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.


## InputModel

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### ConfirmPassword

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Email

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### Password

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.

### TowerOfDaedelus_WebApp.Areas.Identity.Pages.Account.RegisterModel.OnGetAsync(returnUrl)

asyncronous method called any time a GET request is recieved

| Name | Description |
| ---- | ----------- |
| returnUrl | *System.String*<br>the url to be executed on callback |

#### Returns

task completion status

### TowerOfDaedelus_WebApp.Areas.Identity.Pages.Account.RegisterModel.OnPostAsync(returnUrl)

asyncronous method called any time a POST request is recieved

| Name | Description |
| ---- | ----------- |
| returnUrl | *System.String*<br>the url to be executed on callback |

#### Returns

task completion status

### TowerOfDaedelus_WebApp.Areas.Identity.Pages.Account.RegisterModel.ReturnUrl

This API supports the ASP.NET Core Identity default UI infrastructure and is not intended to be used directly from your code. This API may change or be removed in future releases.


## ContactModel

a page that displays the contact information of the development team

### OnGet

a method that is executed whenever a get request is recieved


## ErrorModel

a page that is displayed whenever a error occurs

### Constructor(logger)

default constructor

| Name | Description |
| ---- | ----------- |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedelus_WebApp.Pages.ErrorModel}*<br>the logger used to log messages |

### OnGet

method that is executed whenever a get request is recieved obtains and siplayes the request ID

### RequestId

the primary key of the request that had an error

### ShowRequestId

whether or not the requestId should be displayed


## IndexModel

A page that acts as the home page of the website

### Constructor(logger)

default constructor

| Name | Description |
| ---- | ----------- |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedelus_WebApp.Pages.IndexModel}*<br>the logger used to log messages |

### OnGet

method called whenever a get request is executed


## PointBuyCalculatorModel

a page that allows users to calculate ability scores using a modified point-buy model TODO: convert this page to a blazor page instead

### Constructor(logger)

default constructor

| Name | Description |
| ---- | ----------- |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedelus_WebApp.Pages.PlayerTools.PointBuyCalculatorModel}*<br>the logger used to log messages |

### IntAgility

the current value of the agility ability score

### IntConstitution

the current value of the constitution ability score

### IntMind

the current value of the mind ability score

### IntPoints

the current amount of points the user has to spend

### IntSoul

the current value of the soul ability score

### IntStrength

the current value of the strength ability score

### OnGet

method that is executed any time a GET request is recieived populates all fields on the page with their values

### OnPost

method that is executed any time a POST request is recieved

#### Returns



### OnPostAglDown

method that is executed any time a POST request is recieved from the agility down button

#### Returns

a PageResult object that renders the page

### OnPostAglUp

method that is executed any time a POST request is recieved from the agility up button

#### Returns

a PageResult object that renders the page

### OnPostConDown

method that is executed any time a POST request is recieved from the constitution down button

#### Returns

a PageResult object that renders the page

### OnPostConUp

method that is executed any time a POST request is recieved from the constitution up button

#### Returns

a PageResult object that renders the page

### OnPostMndDown

method that is executed any time a POST request is recieved from the mind down button

#### Returns

a PageResult object that renders the page

### OnPostMndUp

method that is executed any time a POST request is recieved from the mind up button

#### Returns

a PageResult object that renders the page

### OnPostSolDown

method that is executed any time a POST request is recieved from the soul down button

#### Returns

a PageResult object that renders the page

### OnPostSolUp

method that is executed any time a POST request is recieved from the soul up button

#### Returns

a PageResult object that renders the page

### OnPostStrDown

method that is executed any time a POST request is recieved from the strength down button

#### Returns

a PageResult object that renders the page

### OnPostStrUp

method that is executed any time a POST request is recieved from the strength up button

#### Returns

a PageResult object that renders the page

### SessionKeyIntAgility

constant string representing the agility ability score

### SessionKeyIntConstitution

constant string representing the constitution ability score

### SessionKeyIntMind

constant string representing the mind ability score

### SessionKeyIntPoints

constant string representing the total points a user has

### SessionKeyIntSoul

constant string representing the soul ability score

### SessionKeyIntStrength

constant string representing the strength ability score


## PrivacyModel

A page detailing the privacy policy of the site

### Constructor(logger)

default constructor

| Name | Description |
| ---- | ----------- |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedelus_WebApp.Pages.PrivacyModel}*<br>the logger being used to log messages |

### OnGet

method called whenever a get request is executed
