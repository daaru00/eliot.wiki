# Alexa
## Setup Alexa Skill

Got to your Smart Home Skill page on **Build** tab (the tab selected by default) and Insert this configurations:

[[assets/imgs/alexa-skill-create.png]]

### Section: Payload version

Leave the default value selected **v3 (preferred)**.

[[assets/imgs/alexa-skill-payload.png]]

### Section: Smart Home service endpoint

Insert in **Default endpoint** text fields the stack's output **AlexaLambdaARN** value, this have to be an ARN format: `arn:aws:lambda:<region>:<accountid>:function:eliot-test-alexa`

[[assets/imgs/alexa-skill-endpoint.png]]
