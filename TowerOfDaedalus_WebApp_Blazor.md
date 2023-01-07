# TowerOfDaedalus_WebApp_Blazor

<table>
<tbody>
<tr>
<td><a href="#revalidatingidentityauthenticationstateprovider\`1">RevalidatingIdentityAuthenticationStateProvider\`1</a></td>
<td><a href="#errormodel">ErrorModel</a></td>
</tr>
<tr>
<td><a href="#resources">Resources</a></td>
</tr>
</tbody>
</table>


## RevalidatingIdentityAuthenticationStateProvider\`1



#### Type Parameters

- TUser - 

### Constructor(loggerFactory, scopeFactory, optionsAccessor)



| Name | Description |
| ---- | ----------- |
| loggerFactory | *Microsoft.Extensions.Logging.ILoggerFactory*<br> |
| scopeFactory | *Microsoft.Extensions.DependencyInjection.IServiceScopeFactory*<br> |
| optionsAccessor | *Microsoft.Extensions.Options.IOptions{Microsoft.AspNetCore.Identity.IdentityOptions}*<br> |

### RevalidationInterval



### ValidateAuthenticationStateAsync(authenticationState, cancellationToken)



| Name | Description |
| ---- | ----------- |
| authenticationState | *Microsoft.AspNetCore.Components.Authorization.AuthenticationState*<br> |
| cancellationToken | *System.Threading.CancellationToken*<br> |

#### Returns




## ErrorModel

Blazor error page class

### Constructor(logger)

Default constructor for the error page

| Name | Description |
| ---- | ----------- |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedalus_WebApp_Blazor.Pages.ErrorModel}*<br>Logger for logging messages |

### OnGet

method to run on get request

### RequestId

Id for the current request

### ShowRequestId

boolean for if the request ID should be shown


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
