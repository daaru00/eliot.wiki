## Deploy the application

Click on [this link](https://console.aws.amazon.com/lambda/home#/create/app?applicationId=arn:aws:serverlessrepo:eu-west-1:597720084096:applications/eliot).

Otherwise open [AWS Serverless Application Repository](https://console.aws.amazon.com/serverlessrepo/home?region=eu-west-1#/available-applications) and search it using keyword "eliot"

[[assets/imgs/app-search.png]]

## Parameters values

All parameters can be configured as [SSM Parameter](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) using a custom syntax appending `ssm:` to the parameter path. 

If value is stored into `/my/parameter/path/value` SSM Parameter use this value:
```
ssm:/my/parameter/path/value
```
(support both `String` and `SecureString` parameter types)

Stack parameter values are passed to Lambda functions environment variables, using [Middy SSM middleware](https://github.com/middyjs/middy/tree/master/packages/ssm) to evaluate values at runtime. Values threaded with this method are never stored in plain text, neither in Stack parameter of Lambda environment variable.

Suggested parameters: 

- GoogleAPIKey (String)
- GoogleJWT (SecureString)
- AlexaClientId (String)
- AlexaClientSecret (SecureString)

## OAuth configurations

Go to **Specify Details** section and fill the first section **OAuth Credentials**, a valid option could be an online string generator like [random-string-generator](http://www.unit-conversion.info/texttools/random-string-generator/) or using `pwgen` command:  
```bash
pwgen -n 20 # for ClientId parameter
pwgen -n 40 # for ClientSecret parameter 
```
[[assets/imgs/stack-oauth.png]]

## Google Home configurations

[[assets/imgs/stack-google-home.png]]

### Project ID

If you want to connect Google Home fill this section, grab your project id from the [developer console](https://console.actions.google.com) url, you should be on a URL like `https://console.actions.google.com/u/0/project/aaaaaa-00000/overview` where `aaaaaa-00000` is your project id.

Copy it and valorize the **GoogleProjectId** stack parameter.

### API Key

To create a Google API Key required for proactive notification on devices lists change go to [Cloud Platform Console](https://console.cloud.google.com/project), then go to the Projects page. Select the project that matches your smart home project id.

Enable the [Google HomeGraph API](https://console.cloud.google.com/apis/api/homegraph.googleapis.com/overview).

Generate an API key. From the left navbar, select **Credentials** under **APIs & Services**. Click the **Create Credentials** button and select API key. 

Now you can see and copy the **API key**, then valorize the **GoogleAPIKey** stack parameter.

### JWT Token

In order to report Thing's state changes is required to create a JWT token to use Google HomeGraph API as an authenticated user. In the [Cloud Platform Console](https://console.cloud.google.com/project), go to the Create [service account key page](https://console.cloud.google.com/apis/credentials/serviceaccountkey).

From the **Service account** list, select **New service account**, then in the **Service account name** field enter a name and in the **Service account ID** field enter a ID. From the **Role** list, select **Service Accounts > Service Account Token Creator** and for **Key type** select the **JSON** option.

When click on **Create** button a download will start with the JWT token content, open that file and copy the content into **GoogleJWT** stack parameter.

Use a tool like [JSON Minifier](https://codebeautify.org/jsonminifier) to minify the content and strip newlines into a single string value.

## Alexa configurations

[[assets/imgs/stack-alexa.png]]

### Skill ID

Got to **Build** tab and get your Skill id from the section **2. Smart Home service endpoint** aside **Your Skill ID** label. 
It should be an ARN, similar to `amzn1.ask.skill.aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaa`, copy it and set **AlexaSkillId** stack parameter.

### Notification Endpoint

Got to **Build** tab and click on the link **Permissions** from the left menu. Enable the **Send Alexa Events** checkbox and copy the **Client Id** and **Client Secret** values into respective stack parameter.

[[assets/imgs/alexa-premissions.png]]

Select the **AlexaEndpoint** closer to you, pay attention to this configuration, Alexa authentication is [regional dependent](https://developer.amazon.com/it/docs/smarthome/send-events-to-the-alexa-event-gateway.html#endpoints), so if you select the wrong configuration the application will not be able to send events to Alexa endpoint.

## Review and create

Proceed to tick the **custom IAM roles and resource policies** checkbox:

[[assets/imgs/app-acknowledge.png]]

then press the **Deploy** button and wait until deploy is completed.
