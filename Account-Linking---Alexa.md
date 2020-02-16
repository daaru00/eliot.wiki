# Alexa
## Setup Alexa account linking

Go to your Smart Home Skill dashboard from [developer console](https://developer.amazon.com/alexa/console/ask) and then proceed to **Account Linking** section.

## Account Linking

Insert the the stack's outputs as follow:

- Authorization URI: **OAuthEndpoint**
- Access Token URI: **OAuthTokenEndpoint**
- Client ID: **OAuthClientId**
- Client secret: **OAuthClientSecret**
- Client Authentication Scheme: select **Credentials in request body**
- Scope: insert any value, for example: **nope**

[[assets/imgs/alexa-account-linking.png]]
