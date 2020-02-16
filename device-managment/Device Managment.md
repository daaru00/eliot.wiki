---
title: Overview
lang: en-US
---

You should be familiar with [AWS IoT Core](https://aws.amazon.com/iot-core/) service, this will allow you to control your device connected to Google Home end/or Alexa. You have to implement the device [Shadow](https://docs.aws.amazon.com/iot/latest/developerguide/device-shadow-data-flow.html) updates on your RaspberryPI or Arduino.

Here a basic example how to use this service on a RaspberryPI using NodeJS: [aws-iot-example](https://github.com/daaru00/aws-iot-example)

## Setup IoT Things

Now you are ready to connect your AWS IoT things, go to the AWS Console and select **IoT Core** service. 

### Create a new Thing Type

Now go to **Manage** then **Types** and create a new type. A suggested type name can be **SmartHome**, the required configuration is to create two searchable attributes under **Set searchable thing attributes** section. 

Create these respecting the lowercase:
- sync
- type

### Connect new and existing IoT Things

Open an existing Thing and set the create types **SmartHome**, valorize the *sync* attribute with: **enable**. Then set the *type* attribute based on the things type, for example: *Light*.

## Control IoT Things

Now you can control you device from Google Home or Alexa device, also from their smartphone applications.
