# Google
## Setup Google account linking

Go to your Smart Home Action project page, on the left menu under **Advanded Option** select **Account linking** and insert this configurations:

## Section: Account creation

Select **No** option.

[[assets/imgs/google-account-linking-creation.png]]

## Section: Linking type

Select **OAuth** and **Authorization code**.

[[assets/imgs/google-account-linking-type.png]]

## Section: Client information

Insert the the stack's outputs as follow:

- Client ID: **OAuthClientId**
- Client secret: **OAuthClientSecret**
- Authorization URL: **OAuthEndpoint**
- Token URL: **OAuthTokenEndpoint**

[[assets/imgs/google-account-linking-oauth.png]]

## Section: Configure your client (optional) 

Leave empty

[[assets/imgs/google-account-linking-scope.png]]

## Section: Testing instructions

Insert any value, for example: *nope*. This actions will not be submitted for Google approval so will not be tested.

[[assets/imgs/google-account-linking-testing.png]]
