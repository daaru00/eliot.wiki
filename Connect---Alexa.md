# Alexa
## Setup Alexa Skill

Open your Smart Home Skill page under **Build** tab (selected by default) and set this configurations:

[[assets/imgs/alexa-skill-create.png]]

### Section: Payload version

Leave the default value **v3 (preferred)**.

[[assets/imgs/alexa-skill-payload.png]]

### Section: Smart Home service endpoint

Insert in **Default endpoint** field the stack's output **AlexaLambdaARN**, this have to be an ARN format: `arn:aws:lambda:<region>:<accountid>:function:eliot-test-alexa`

[[assets/imgs/alexa-skill-endpoint.png]]
