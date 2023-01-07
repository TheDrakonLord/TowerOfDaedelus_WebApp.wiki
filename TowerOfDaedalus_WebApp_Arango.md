# TowerOfDaedalus_WebApp_Arango

<table>
<tbody>
<tr>
<td><a href="#arangoservicecollectionextensions">ArangoServiceCollectionExtensions</a></td>
<td><a href="#iarangoutils">IArangoUtils</a></td>
</tr>
<tr>
<td><a href="#arangorolestore">ArangoRoleStore</a></td>
<td><a href="#arangouserstore">ArangoUserStore</a></td>
</tr>
<tr>
<td><a href="#arangoschema">ArangoSchema</a></td>
<td><a href="#collection">Collection</a></td>
</tr>
<tr>
<td><a href="#documents">Documents</a></td>
<td><a href="#charactersheets">CharacterSheets</a></td>
</tr>
<tr>
<td><a href="#dierolls">DieRolls</a></td>
<td><a href="#edges">Edges</a></td>
</tr>
<tr>
<td><a href="#equipment">Equipment</a></td>
<td><a href="#equipmenttraits">EquipmentTraits</a></td>
</tr>
<tr>
<td><a href="#featuredarticles">FeaturedArticles</a></td>
<td><a href="#gmrequests">GMRequests</a></td>
</tr>
<tr>
<td><a href="#languages">Languages</a></td>
<td><a href="#missionapplications">MissionApplications</a></td>
</tr>
<tr>
<td><a href="#npcapplications">NPCApplications</a></td>
<td><a href="#npcdescriptions">NPCDescriptions</a></td>
</tr>
<tr>
<td><a href="#origintraits">OriginTraits</a></td>
<td><a href="#playerapplications">PlayerApplications</a></td>
</tr>
<tr>
<td><a href="#primarytraits">PrimaryTraits</a></td>
<td><a href="#questlist">QuestList</a></td>
</tr>
<tr>
<td><a href="#roleclaims">RoleClaims</a></td>
<td><a href="#roles">Roles</a></td>
</tr>
<tr>
<td><a href="#rpschedule">RPSchedule</a></td>
<td><a href="#temporarytraits">TemporaryTraits</a></td>
</tr>
<tr>
<td><a href="#userclaims">UserClaims</a></td>
<td><a href="#userlogins">UserLogins</a></td>
</tr>
<tr>
<td><a href="#users">Users</a></td>
<td><a href="#usertokens">UserTokens</a></td>
</tr>
<tr>
<td><a href="#visiontypes">VisionTypes</a></td>
<td><a href="#visitorpass">VisitorPass</a></td>
</tr>
<tr>
<td><a href="#graph">Graph</a></td>
<td><a href="#utilities">Utilities</a></td>
</tr>
</tbody>
</table>


## ArangoServiceCollectionExtensions

Service collection extensions for dependency injection of arango utilities

### AddArangoConfig(services, config)

Adds arango configuration options

| Name | Description |
| ---- | ----------- |
| services | *Microsoft.Extensions.DependencyInjection.IServiceCollection*<br>IServiceCollection called by dependency injection |
| config | *Microsoft.Extensions.Configuration.IConfiguration*<br>IConfiguration called by dependency injection |

#### Returns

IServiceCollection with Configuration options applied

### AddArangoDependencyGroup(services)

adds arango dependency group

| Name | Description |
| ---- | ----------- |
| services | *Microsoft.Extensions.DependencyInjection.IServiceCollection*<br>IServiceCollection called by dependency injection |

#### Returns

IServiceCollection with services added


## IArangoUtils

Interfance for defining arango utility classes


## ArangoRoleStore

Custome Role Store class that changes the data provider for Microsoft Identity from SQL to Arango

### CreateAsync(role, cancellationToken)

creates a new role in a store as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| role | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Roles*<br>The role to create in the store |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

A Task that represents the IdentityResult of the asynchronous query

*System.NotImplementedException:* 

### DeleteAsync(role, cancellationToken)

deletes a role from the store as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| role | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Roles*<br>The role to delete from the store |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

A Task that represents the IdentityResult of the asynchronous query

*System.NotImplementedException:* 

### Dispose

dispose the stores

*System.NotImplementedException:* 

### FindByIdAsync(roleId, cancellationToken)

Finds the role who has the specified ID as an asynchornous operation

| Name | Description |
| ---- | ----------- |
| roleId | *System.String*<br>The role ID to look for |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

A Task that result of the look up

*System.NotImplementedException:* 

### FindByNameAsync(normalizedRoleName, cancellationToken)

Finds the role who has the specified normalized name as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| normalizedRoleName | *System.String*<br>The normalized role name to look for |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

A Task that result of the look up

*System.NotImplementedException:* 

### GetNormalizedRoleNameAsync(role, cancellationToken)

Get a role's normalized name as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| role | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Roles*<br>The role whose normalized name should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

A Task that contains the name of the role

*System.NotImplementedException:* 

### GetRoleIdAsync(role, cancellationToken)

Gets the ID for a role from the store as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| role | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Roles*<br>the role whose ID should be returned |
| cancellationToken | *System.Threading.CancellationToken*<br>the CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

A Task that contains the ID of the role

*System.NotImplementedException:* 

### GetRoleNameAsync(role, cancellationToken)

Gets the name of a role from the store as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| role | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Roles*<br>The role whose name should be returned |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

A Task that contains the name of the role

*System.NotImplementedException:* 

### Roles

a navigation property for the roles the store contains

### SetNormalizedRoleNameAsync(role, normalizedName, cancellationToken)

Set a role's normalized name as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| role | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Roles*<br>The role whose normalized name should be set |
| normalizedName | *System.String*<br>The normalized name to set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetRoleNameAsync(role, roleName, cancellationToken)

Sets the name of a role in the store as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| role | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Roles*<br>The role whose name should be set |
| roleName | *System.String*<br>The name of the role |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### UpdateAsync(role, cancellationToken)

Updates a role in a store as an asynchronous operation.

| Name | Description |
| ---- | ----------- |
| role | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Roles*<br>The role to update in the store |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

A Task that represents the IdentityResult of the asynchronous query

*System.NotImplementedException:* 


## ArangoUserStore

custom User Store class that changes the data provider for the Microsoft Identity Framework from SQL to Arango

### AddClaimsAsync(user, claims, cancellationToken)

Adds the claims given to the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to add the claim to |
| claims | *System.Collections.Generic.IEnumerable{System.Security.Claims.Claim}*<br>The claim to add to the user |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### AddLoginAsync(user, login, cancellationToken)

Adds the login given to the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to add the login to |
| login | *Microsoft.AspNetCore.Identity.UserLoginInfo*<br>The login to add to the user |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### AddToRoleAsync(user, roleName, cancellationToken)

Adds the given normalizedRolename to the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to add the role to |
| roleName | *System.String*<br>The role to add |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### CreateAsync(user, cancellationToken)

Creates the specified user in the user store

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to create |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### DeleteAsync(user, cancellationToken)

Deletes the specified user from the user store

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to delete |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### Dispose

Dispose the store

*System.NotImplementedException:* 

### FindByEmailAsync(normalizedEmail, cancellationToken)

Gets the user, if any, associated with the specified, normalized email address

| Name | Description |
| ---- | ----------- |
| normalizedEmail | *System.String*<br>The normalized email address to return the user for |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### FindByIdAsync(userId, cancellationToken)

Finds and returns a user, if any, who has the specified userId

| Name | Description |
| ---- | ----------- |
| userId | *System.String*<br>The user ID to search for |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### FindByLoginAsync(loginProvider, providerKey, cancellationToken)

Retrieves the user associated with the specified login provider and login provider key

| Name | Description |
| ---- | ----------- |
| loginProvider | *System.String*<br>The login provider who provided the providerKey |
| providerKey | *System.String*<br>The key provided by the loginProvider to identify a user |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### FindByNameAsync(normalizedUserName, cancellationToken)

Finds and returns a user, if any, who has the specified normalized user name

| Name | Description |
| ---- | ----------- |
| normalizedUserName | *System.String*<br>The normalized user name to search for |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetAccessFailedCountAsync(user, cancellationToken)

Retrieves the current failed access count for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose failed access count should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetClaimsAsync(user, cancellationToken)

get the claims associated with the specified user as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose claims should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetEmailAsync(user, cancellationToken)

Gets the email address for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose email should be returned |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetEmailConfirmedAsync(user, cancellationToken)

Gets a flag indicating whether the email address for the specified user has been verified. true if the email address is verified otherwise false

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose email confirmation status should be returned |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetLockoutEnabledAsync(user, cancellationToken)

Retrieves a flag indicating whether user lockout can be enabled for a specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose ability to be locked out should be returned |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetLockoutEndDateAsync(user, cancellationToken)

Gets the last DateTimeOffset a user's last lockout expired, if any. Any time in the past should indicate a user is not locked out

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose lockout date should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetLoginsAsync(user, cancellationToken)

retrieves the associated logins for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose associated logins to retrieve |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetNormalizedEmailAsync(user, cancellationToken)

returns the normalized email for the specicfied user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose email address to retrieve |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetNormalizedUserNameAsync(user, cancellationToken)

gets the normalized username for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose normalized name should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetPasswordHashAsync(user, cancellationToken)

gets the password hash for a user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to retrieve the password hash for |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetPhoneNumberAsync(user, cancellationToken)

Gets the telephone number, if any, for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose telephone number should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetPhoneNumberConfirmedAsync(user, cancellationToken)

gets a flag indicating whether the specified user's telephone number has been confirmed

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to return a flag for, indicating whether their telephone number is confirmed |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetRolesAsync(user, cancellationToken)

retrieves the soles the specified user is a member of

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose roles should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetSecurityStampAsync(user, cancellationToken)

get the security stamp for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose security stamp should be set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetTwoFactorEnabledAsync(user, cancellationToken)

returns a flag indicating whether the specified user has two factor authentication enabled or not, as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose two factor authentication enabled status should be set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetUserIdAsync(user, cancellationToken)

gets the user identifier for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose identifier should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetUserNameAsync(user, cancellationToken)

gets the user name for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose name should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetUsersForClaimAsync(claim, cancellationToken)

retrieves all users with the specified claim

| Name | Description |
| ---- | ----------- |
| claim | *System.Security.Claims.Claim*<br>The claim whose users should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### GetUsersInRoleAsync(roleName, cancellationToken)

retrieves al users in the specified role

| Name | Description |
| ---- | ----------- |
| roleName | *System.String*<br>The role whose users should be retrieved |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### HasPasswordAsync(user, cancellationToken)

returns a flag indicating if the specified user has a password

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to retrieve the password hash for |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### IncrementAccessFailedCountAsync(user, cancellationToken)

records that a failed access has occurred, incrementing the failed access count

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose cancellation count should be incremented |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### IsInRoleAsync(user, roleName, cancellationToken)

returns a flag indicating if the specified user is a member of the given normalizedRoleName

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose role membership should be checked |
| roleName | *System.String*<br>The role to check membership of |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### RemoveClaimsAsync(user, claims, cancellationToken)

removes the claims given from the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to remove the claims from |
| claims | *System.Collections.Generic.IEnumerable{System.Security.Claims.Claim}*<br>The claim to remove |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### RemoveFromRoleAsync(user, roleName, cancellationToken)

removes the given normalizedRoleName from the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to remove the role from |
| roleName | *System.String*<br>The role to remove |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### RemoveLoginAsync(user, loginProvider, providerKey, cancellationToken)

removes the loginProvider given from the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to remove the login from |
| loginProvider | *System.String*<br>The login to remove from the user |
| providerKey | *System.String*<br>The key provided by the loginProvider to identify a user |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### ReplaceClaimAsync(user, claim, newClaim, cancellationToken)

Replaces the claim on the specified user, with the newClaim

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to replace the claim on |
| claim | *System.Security.Claims.Claim*<br>The claim replace |
| newClaim | *System.Security.Claims.Claim*<br>The new claim replacing the claim |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### ResetAccessFailedCountAsync(user, cancellationToken)

reset a user's failed access count

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose failed access count should be reset |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetEmailAsync(user, email, cancellationToken)

sets the email address for a user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose email should be set |
| email | *System.String*<br>The email to set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetEmailConfirmedAsync(user, confirmed, cancellationToken)

sets the flag indicating whether the specified user's email address has been confirmed or not

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose email confirmation status should be set |
| confirmed | *System.Boolean*<br>A flag indicating if the email address has been confirmed, true if the address is confirmed otherwise false |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetLockoutEnabledAsync(user, enabled, cancellationToken)

set the flag indicating if the specified user can be locked out

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose ability to be locked out should be set |
| enabled | *System.Boolean*<br>A flag indicating if lock out can be enabled for the specified user |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetLockoutEndDateAsync(user, lockoutEnd, cancellationToken)

locks out a user until the specified end date has passed. Setting a end date in the past immediiately unlocks a user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose lockout date should be set |
| lockoutEnd | *System.Nullable{System.DateTimeOffset}*<br>The DateTimeOffset after which the user's lockout should end |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetNormalizedEmailAsync(user, normalizedEmail, cancellationToken)

sets the normalized email for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose email address to set |
| normalizedEmail | *System.String*<br>The normalized email to set for the specified user |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetNormalizedUserNameAsync(user, normalizedName, cancellationToken)

sets the given normalized name for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose name should be set |
| normalizedName | *System.String*<br>The normalized name to set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetPasswordHashAsync(user, passwordHash, cancellationToken)

Sets the password hash for a user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to set the password hash for |
| passwordHash | *System.String*<br>The password hash to set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetPhoneNumberAsync(user, phoneNumber, cancellationToken)

sets the telephone number for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose telephone number should be set |
| phoneNumber | *System.String*<br>The telephone number to set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetPhoneNumberConfirmedAsync(user, confirmed, cancellationToken)

sets a flag indicating if the specified user's phone number has been confirmed

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose telephone number confirmation status should be set |
| confirmed | *System.Boolean*<br>A flag indicating whether the user's telephone number has been confirmed |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetSecurityStampAsync(user, stamp, cancellationToken)

sets the provided security stamp for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose security stamp should be set |
| stamp | *System.String*<br>The security stamp to set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetTwoFactorEnabledAsync(user, enabled, cancellationToken)

sets a flag indicating whether the specified user has two factor authentication enabled or not, as an asynchronous operation

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose two factor authentication enabled status should be set |
| enabled | *System.Boolean*<br>A flag indicating whether the specified user has two factor authentication enabled |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### SetUserNameAsync(user, userName, cancellationToken)

sets the given userName for the specified user

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user whose name should be set |
| userName | *System.String*<br>The user name to set |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### UpdateAsync(user, cancellationToken)

updates the specified user in the user store

| Name | Description |
| ---- | ----------- |
| user | *TowerOfDaedalus_WebApp_Arango.Schema.Documents.Users*<br>The user to update |
| cancellationToken | *System.Threading.CancellationToken*<br>The CancellationToken used to propagate notifications that the operation should be canceled |

#### Returns

The Task that represents the asynchronous operation

*System.NotImplementedException:* 

### Users

A navigation property for the users the store contains


## ArangoSchema

Full arango schema definition to assist with creating the database

### Collections

list of collections to be added

### Graphs

list of graphs to be added


## Collection

Class that defines an Arango collection

### Constructor(name, waitForSync, type)

default constructor

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>the name of the collection |
| waitForSync | *System.Boolean*<br>whether arango should wait to send a response until the collection is committed |
| type | *ArangoDBNetStandard.CollectionApi.Models.CollectionType*<br>the type of collection |

### Name

The name of the collection

### Type

The type of collection

### WaitForSync

whether arango should wait to send a response until the collection is committed


## Documents

class defining documents that can be added to arango


## CharacterSheets

A character sheet for a player character

### _key

the primary key automatically generated by arango

### Constructor(userId, isVisible, previouslyNpc, isApproved, isReviewed)

default constuctor

| Name | Description |
| ---- | ----------- |
| userId | *System.String*<br>the primary key of the user who owns the character |
| isVisible | *System.Boolean*<br>whether or not the character sheet is publicly visible |
| previouslyNpc | *System.Boolean*<br>whether or not the character was previously an NPC |
| isApproved | *System.Boolean*<br>whether or not the character sheet is approved |
| isReviewed | *System.Boolean*<br>whether or not the character sheet has been reviewed |

### Agility

the character's Agility ability score

### AvatarUrl

a Url link to an image to be used as the character's avatar

### Biography

A summary of the character's life history

### Constitution

the character's Constitution ability score

### EnergyPoints

the character's total used energy points

### IsApproved

whether or not the character sheet is approved

### IsReviewed

whether or not the character sheet has been reviewed

### IsVisible

whether the character sheet is publicly visible

### LastChanged

the date and time the character was last changed

### Mind

The character's Mind ability score

### Name

the name of the character

### Occupation

the character's occupation

### OccupationDescription

a description of the character's occupation

### PhysicalDescription

a description of the character's physical appearance

### PreviouslyNPC

whether or not the character was previously an NPC

### Soul

the character's Soul ability score

### Strength

the character's Strength ability score

### TraitPoints

the character's total used trait points

### UserId

the primary key of the user who owns the character sheet


## DieRolls

represents a single die roll made within the system

### _key

the primary key automatically generated by arango

### Constructor(userId, isAdvantage, isDisadvantage, isDeathRoll)

default constructor

| Name | Description |
| ---- | ----------- |
| userId | *System.String*<br>the primary key of the user who made the die roll |
| isAdvantage | *System.Boolean*<br>whether or not the roll was made with advantage |
| isDisadvantage | *System.Boolean*<br>whether or not the roll was made with disadvantage |
| isDeathRoll | *System.Boolean*<br>whether or not the roll is a death roll |

### CharacterAbility

the ability score modifier applied to the roll

### DetailedResult

a detailed description of the result of the roll

### DieType

the type of dice rolled

### GMRollModifier

the modifier applied to the roll by the game master

### IsAdvantage

whether or not the roll was made with advantage

### IsDeathRoll

whether or not the roll is a death roll

### IsDisadvantage

whether or not the roll was made with disadvantage

### NumOfRolls

the number of rolls made

### Result

the result of the roll

### SourceCharacterId

the primary key of the character

### Timestamp

the date and time the roll was made

### UserId

the primary key of the user who made the roll


## Edges

Represents an edge or a relationshiop between two documents referred to as vertexes

### _from

a document handle representing the origin vertex of the edge expressed in the format collection/_key

### _key

the primary key automatically generated by Arango

### _to

a document handle representing the destination vertex of the edge expressed in the format collection/_key

### Constructor(from, to)

Default constructor

| Name | Description |
| ---- | ----------- |
| from | *System.String*<br>a document handle representing the origin vertex of the edge |
| to | *System.String*<br>a document handle representing the destination vertex of the edge |

### Type

a description of the relationship the edge represents


## Equipment

represents a definition of a single piece of the character's equipment and items

### _key

primary key automatically generated by Arango

### Constructor(characterId)

default constructor

| Name | Description |
| ---- | ----------- |
| characterId | *System.String*<br>primary key of the character sheet this equipment belongs to |

### CharacterId

the primary key of the character sheet this equipment belongs to

### Cost

the monetary value of this equipment

### Description

the description of this equipment

### Name

the name of this equipment

### Weight

the weight of this equipment


## EquipmentTraits

traits and benefits provided by a character's equipment

### _key

the primary key automatically generated by Arango

### Constructor(characterId, isVisible, isPassive)

default constructor

| Name | Description |
| ---- | ----------- |
| characterId | *System.String*<br>the primary key of the character sheet this trait belongs to |
| isVisible | *System.Boolean*<br>whether or not the trait is publicly visible |
| isPassive | *System.Boolean*<br>whether or not the trait is a passive trait |

### AbilityPointCost

the total ability point cost of the trait

### CharacterId

the primary key of the character sheet this trait belongs to

### Description

a description of the trait

### EnergyCost

the total energy cost of the trait

### IsPassive

whether or not the trait is a passive trait

### IsVisible

whether or not the trait is publicly visible

### Name

the name of the trait


## FeaturedArticles

Represents an article to be featured on the home page

### _key

the primary key automatically generated by arango

### Constructor(isFeatured)

default constructor

| Name | Description |
| ---- | ----------- |
| isFeatured | *System.Boolean*<br>whether or not the article is currently featured |

### ArticleUrl

the Url of the article

### IsFeatured

whether or not the article is currently featured


## GMRequests

represents a single request for game master's prescence

### _key

the primary key automatically generated by arango

### Constructor(requesterId, isComplete, isRelayed)

default constructor

| Name | Description |
| ---- | ----------- |
| requesterId | *System.String*<br>the primary key of the user who submitted the request |
| isComplete | *System.Boolean*<br>whether or not the request is complete |
| isRelayed | *System.Boolean*<br>whehter or not the request has been relayed |

### IsComplete

whether or not the request is complete

### IsRelayed

whether or not the request has been relayed to discord

### RequesterId

the primary key of the user who submitted the request

### RequesterLocation

the location (in the map) of the user who submitted the request

### RequestReason

the reason for the request

### Timestamp

the date and time the request was submitted

### Urgency

the value of an Enumeration representing the urgency of the request


## Languages

A definition of a language

### _key

primary key automatically generated by Arango

### Constructor(traitId)

default constructor

| Name | Description |
| ---- | ----------- |
| traitId | *System.String*<br>the primary key of the origin trait this language belongs to |

### Description

a description of this language

### Name

the name of this language

### TraitId

the primary key of the origin trait this language belongs to


## MissionApplications

an application from a user for a mission to be held

### _key

the primary key automatically generated by arango

### Constructor(userId, isApproved, isDenied, isUnderReview)

default constructor

| Name | Description |
| ---- | ----------- |
| userId | *System.String*<br> |
| isApproved | *System.Boolean*<br> |
| isDenied | *System.Boolean*<br> |
| isUnderReview | *System.Boolean*<br> |

### InformationSought

the information the mission seeks to obtain

### IsApproved

whether or not the mission has been approved

### IsDenied

whehter or not the mission has been denied

### IsUnderReview

whether or not the mission is udner review

### RelevantExteriorGM

the external game master who is involved with the mission

### TeamDescription

a description of the team undertaking the mission

### UserId

the primary key of the user who submitted the application


## NPCApplications

an application from a user to become an NPC

### _key

the primary key automatically generated by arango

### Constructor(userId, isApproved, isDenied, isUnderReview)

default constructor

| Name | Description |
| ---- | ----------- |
| userId | *System.String*<br>the primary key of the user who submitted the application |
| isApproved | *System.Boolean*<br>whether or not the application has been approved |
| isDenied | *System.Boolean*<br>whether or not the application has been denied |
| isUnderReview | *System.Boolean*<br>whether or not the application is under review |

### Experience1

the first example of roleplay experience provided by the user

### Experience2

the second example of roleplay experience provided by the user

### Experience3

the third example of roleplay experience provided by the user

### Experience4

the fourth example of roleplay experience provided by the user

### Experience5

the fifth example of roleplay experience provided by the user

### ExperienceLevel

a numerical scale of how much experience the user has in roleplay

### IsApproved

whether or not the application has been approved

### IsDenied

whether or not the application has been denied

### IsUnderReview

whether or not the application is under review

### UserId

The primary key of the user who submitted the application

### Vouch1

the first person vouching for the user

### Vouch2

the second person vouching for the user

### Vouch3

the third person vouching for the user


## NPCDescriptions

represents a description of an NPC

### _key

the primary key automatically generated by arango

### Constructor(isVisible, isRecurring, isGMNPC)

default constructor

| Name | Description |
| ---- | ----------- |
| isVisible | *System.Boolean*<br>whether the NPC is publicly visible |
| isRecurring | *System.Boolean*<br>whether or not the NPC is a recurring NPC |
| isGMNPC | *System.Boolean*<br>whether or not the NPC is a GM NPC |

### Affiliation

The npc's orgazational affiliation

### AvatarUrl

A url link to the image for the NPC's avatar

### BriefDescription

a brief description of the NPC

### Description

a full description of the NPC

### Family

a description of the NPC's family

### ImportantEvents

A description of important events the NPC was involved in

### IsGMNPC

whether or not the NPC is a GM NPC

### IsRecurring

whether or not the NPC is a recurring NPC

### IsVisible

whether or not the NPC is publicly visible

### Name

the name of the NPC

### Occupation

the occupation of the NPC

### OccupationDescription

a description of the NPC's occupation

### Player

The current player of the NPC

### Title

the job title of the NPC

### Trivia

Some trivia factoids about the NPC


## OriginTraits

a description of a character's origin

### _key

the primary key automatically generated by Arango

### Constructor(characterId, isVisible)

default constructor

| Name | Description |
| ---- | ----------- |
| characterId | *System.String*<br>the primary key of the character sheet this trait belongs to |
| isVisible | *System.Boolean*<br>whether or not the trait is publicly visible |

### CharacterId

the primary key of the character sheet this trait belongs to

### Description

a description of the trait

### IsVisible

Whether or not the trait is publicly visible

### Name

the name of the trait


## PlayerApplications

represents an application for a user to become a player character

### _key

the primary key automatically generated by arango

### Constructor(userId, isApproved, isDenied, isUnderReview)

default constructor

| Name | Description |
| ---- | ----------- |
| userId | *System.String*<br>the primary key of the user who submitted the application |
| isApproved | *System.Boolean*<br>whether or not the application has been approved |
| isDenied | *System.Boolean*<br>whether or not the application has been denied |
| isUnderReview | *System.Boolean*<br>whether or not the application is under review |

### Experience1

an example of past experience in vr roleplay

### Experience2

an example of past experience in vr roleplay

### Experience3

an example of past experience in vr roleplay

### Experience4

an example of past experience in vr roleplay

### Experience5

an example of past experience in vr roleplay

### ExperienceLevel

a numerical representation of the level of experience the user has in vr roleplay

### IsApproved

whether or not the application has been approved

### IsDenied

whether or not the application has been denied

### IsUnderReview

whether or not the application is under review

### UserId

the primary key of the user who submitted the applicaiton

### Vouch1

the first person vouching for the user

### Vouch2

the second person vouching for the user

### Vouch3

the third person vouching for the user


## PrimaryTraits

a primary trait to be associated with a character sheet

### _key

the primary key automatically generated by Arango

### Constructor(characterId, isVisible, isPassive, isMajor, isEdge)

default constructor

| Name | Description |
| ---- | ----------- |
| characterId | *System.String*<br>the primary key of the character sheet the trait belongs to |
| isVisible | *System.Boolean*<br>whether or not the trait is publicly visible |
| isPassive | *System.Boolean*<br>whether or not the trait is a passive trait |
| isMajor | *System.Boolean*<br>whether the trait is a major trait or minor trait |
| isEdge | *System.Boolean*<br>whether the trait is an edge or a flaw |

### AbilityPointCost

the total ability point cost of the trait

### CharacterId

the primary key of the character that the trait belongs to

### Description

a description of the trait

### EnergyCost

the total energy point cost of the trait

### IsEdge

Whether the trait is an edge or a flaw

### IsMajor

whether the trait is major trait or a minor trait

### IsPassive

whether or not the trait is a passive trait

### IsVisible

whether or not the trait is publicly visible

### Name

the name of the trait


## QuestList

Represents a quest to be listed on the website

### _key

the primary key automatically generated by arango

### Constructor(authorId, associatedNPC, isActive)

default constructor

| Name | Description |
| ---- | ----------- |
| authorId | *System.String*<br>the primary key of the user who authored the quest |
| associatedNPC | *System.String*<br>the primary key of the NPC associated with the quest |
| isActive | *System.Boolean*<br>whether or not the quest is currently active |

### AssociatedNPC

the primary key of the NPC associated with the quest

### AuthorId

The primary key of the user who authored the quest

### BriefDescription

a brief description of the quest

### Description

a full description of the quest

### EnemyDescription

A description of enemies likely to be encountered during the quest

### IsActive

whether or not the quest is currently active

### Name

the name of the quest

### RewardDescription

A description of the rewards offered for completing the quest


## RoleClaims

Claims that a role has

### _key

the primary key automatically generated by arango

### Constructor(roleid)

default constructor

| Name | Description |
| ---- | ----------- |
| roleid | *System.String*<br>the role's primary key |

### ClaimType

the type of claim

### ClaimValue

the value of the claim

### RoleId

the Role's primary key


## Roles

AspNetCore Identity IRole implementation defines roles that users can be members of

### _key

primary key automatically generated by Arango

### Constructor

Default constructor

### ConcurrencyStamp

random value that should change any time the role is updated

### Id

Alias for _key that allows the identity framework to access it

### Name

The name of the role

### NormalizedName

the normalized name of the role


## RPSchedule

Represents a scheduled state of the RP lobby

### _key

the primary key automatically generated by arango

### Constructor

default constructor

### EndDate

the date and time the status ends

### LobbyStatus

the value of the Enumeration representing the lobby status

### StartDate

the date and time the status begins


## TemporaryTraits

a definition for traits such as status effects, curses, and other temporary traits

### _key

the primary key automatically generated by arango

### Constructor(characterId, isVisible, isPassive)

default constructor

| Name | Description |
| ---- | ----------- |
| characterId | *System.String*<br>the primary key of the character sheet this trait belongs to |
| isVisible | *System.Boolean*<br>whether or not this trait is publicly visible |
| isPassive | *System.Boolean*<br>whehter or not this trait is passive |

### CharacterId

the primary key of the character sheet this trait belongs to

### Description

a description of this trait

### EnergyCost

the total energy cost of this trait

### IsPassive

whether or not this trait is passive

### IsVisible

whether or not this trait is publicly visible

### Name

the name of this trait


## UserClaims

Claims that a user has

### _key

the primary key automatically genrated by Arango

### Constructor(userid)

Default constructor

| Name | Description |
| ---- | ----------- |
| userid | *System.String*<br>the user's user id (the _key value in the user document) |

### ClaimType

the type of claim

### ClaimValue

the value of the claim

### UserId

the user's user id


## UserLogins

Represents each time a user logs in

### _key

the primary key automatically generated by arango

### Constructor(loginProvder, providerKey, userId)

default constructor

| Name | Description |
| ---- | ----------- |
| loginProvder | *System.String*<br>the login provider the user logged in with |
| providerKey | *System.String*<br>the key provided by the login provider |
| userId | *System.String*<br>the user's user id (the _key value of the user document) |

### LoginProvider

the login provider the user logged in with

### ProviderDisplayName

the display name of the provider the user logged in with

### ProviderKey

the key provided by the login provider

### UserId

the user's user Id


## Users

AspNetCore IUser Implementation. Defines data to be stored as a user document

### _key

the primary key automatically generated by arango

### Constructor(userName, accessFailedCount, emailConfirmed, lockoutEnabled, phoneNumberConfirmed, twoFactorEnabled)

default constructor

| Name | Description |
| ---- | ----------- |
| userName | *System.String*<br>the username for the user to log in with |
| accessFailedCount | *System.Int32*<br>the number of times the user has failed to log in |
| emailConfirmed | *System.Boolean*<br>boolean indicating if the user has confirmed their email |
| lockoutEnabled | *System.Boolean*<br>boolean indicating if the user can be locked out |
| phoneNumberConfirmed | *System.Boolean*<br>boolean indicating if the user has confirmed their phone number |
| twoFactorEnabled | *System.Boolean*<br>boolean if the user has enabled two factor authentication |

### AccessFailedCount

the number of times the user has failed to log in

### ConcurrencyStamp

value that should change each time the user data is updated

### DiscordUserName

the user's discord user name

### Email

the user's email

### EmailConfirmed

whether or not the user has confirmed their email address

### Id

Alias for _key that enables the identity framework to reach it

### LockoutEnabled

whether or not the user can be locked out

### LockoutEnd

date and time the user will be unlocked if in the past, the user is unlocked

### NormalizedEmail

the user's normalized email address

### NormalizedUserName

the user's normalized user name

### PasswordHash

the user's hashed password

### PhoneNumber

the user's phone number

### PhoneNumberConfirmed

whether or not the user has confirmed their phone number

### SecurityStamp



### TwoFactorEnabled

whether or not the user has enabled two factor authentication

### UserName

the user's user name


## UserTokens

Tokens generated when a user logs in with a supported third party

### _key

primary key automatically generated by arango

### Constructor(userId, loginProvider, name)

Default constructor

| Name | Description |
| ---- | ----------- |
| userId | *System.String*<br>the primary key of the user that logged in |
| loginProvider | *System.String*<br>the login provider that the user logged in with |
| name | *System.String*<br>the name of the login provider |

### LoginProvider

the login provider that the user logged in with

### Name

The name of the login provider

### UserId

the user ID of the user that logged in

### Value

the value provided by the login provider


## VisionTypes

a definition of how the character percieves the environment around it

### _key

primary key automatically generated by arango

### Constructor(traitId)

default constructor

| Name | Description |
| ---- | ----------- |
| traitId | *System.String*<br>the primary key of the origin trait this vision type belongs to |

### Description

a description of this vision type

### Name

the name of this vision type

### TraitId

the primary key of the origin trait this vision type belongs to


## VisitorPass

represents a request to attend a session as a visiting character

### _key

the primary key automatically generated by arango

### Constructor(userId, isApproved)

default constructor

| Name | Description |
| ---- | ----------- |
| userId | *System.String*<br>the primary key of the user submitting the request |
| isApproved | *System.Boolean*<br>whether or not the request has been approved |

### CharacterId

the primary key of the character sheet the user plans to use

### entryRank

a numerical value representing the number of users who have submitted requests prior to this one for the requested session

### IsApproved

whether or not the request has been approved

### SessionDate

the date and time of the session the user is requesting to attend

### UserId

the primary key of the user submitting the request

### ValidEnd

The latest date and time the the user is permitted to enter the rp. This is null if the request has not yet been approved. if this falue is in the future, the user is permitted to enter the rp, so long as validStart is in the past. a value in the past means the the user is no longer permitted to enter the rp, regardless of the value of ValidStart.

### ValidStart

The earliest date and time that the the user is permitted to enter the rp. This is null if the request has not yet been approved. if this value is in the future, the session has not yet begun, and the user is not permitted to enter the rp yet. a value in the past means that the user is permitted to enter the rp, so long as ValidEnd is in the future.


## Graph

Class defining an Arango named graph

### Constructor(name, edgeDefinitions)

default constructor

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>name of the graph |
| edgeDefinitions | *System.Collections.Generic.List{ArangoDBNetStandard.GraphApi.Models.EdgeDefinition}*<br>list of edge definitions to be added |

### EdgeDefinitions

list of Edge Definitions to be added to the graph

### Name

The name of the graph


## Utilities

Class for establishing and maintaining an arango database

### Constructor(logger)

Default constructor for arango utilities

| Name | Description |
| ---- | ----------- |
| logger | *log4net.Core.ILogger*<br>logging provider for logging messages |

### CreateDB

Checks if the DB exists, If it exists we do nothing. Otherwise, we create the database, collections, and graph with edge definitions

#### Returns

task completion status

*System.Net.Http.HttpRequestException:* This exception is thrown if the https requests return anything but OK
