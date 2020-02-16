Google Home and Alexa require a configuration to provide a fulfillment endpoint to provide devices list, return device state and execute commands. Google Home use a HTTPS endpoint, so this application create an API Gateway endpoint for this purpose. Alexa directly execute a Lambda function, so is not necessary any HTTP/HTTPS endpoint, just provide the function ARN (the identifier).

[Google Home](Connect---Google)

[Alexa](Connect---Alexa)
