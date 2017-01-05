# Overview
momkid is a project for trying to learn aws features(as new aws developer). Sample application is a interaction between 2 ios apps through aws infrastructure.

momkid is application which help connecting mom and his/her kid. At present the only option is communicting regarding their afterschool food options.

# Goals
* As a new to aws enviornment, experiment with aws and get a sample application from end to end ( from source code check-in to application deployment)
* Use less code and more aws features

# Technology
* swift 3.0 for ios development
* javascript (node.js) for server delopement

# Application
   application screen shot/usecase info here.
# ios apps
### momapp
momapp has the options of adding and removing menu items available for his/her kid. Also orders send by the kid can be  viewed. Adding and removing menu items from this app will be notified to kidapp through ios push notifications.

### kidapp
kidapp has the option of viewing the menu items and ordering a particular item which will be notified to momapp through push notifications.

# aws 
following aws features were used
### [api gateway](https://aws.amazon.com/api-gateway/)
### [lambda](https://aws.amazon.com/lambda/)
### [dynamodb](https://aws.amazon.com/dynamodb/)
### [cloudformation](https://aws.amazon.com/cloudformation/)
### [codepipeline](https://aws.amazon.com/codepipeline/)
### [simple notification service](https://aws.amazon.com/sns/)
### [clouldwatch](https://aws.amazon.com/sns/)

# Hardware
 Used Mac for IOS development ( don't have choice here)
 Used both windows and [clould 9](https://c9.io/) for server side development (Node.js)

# Software
* XCode for ios with Swift 3.0
* [clould 9](https://c9.io) 
* [Visual code editor](https://code.visualstudio.com/)

# Tools
*  [node.js] (https://nodejs.org/en/)
*  [mocha for javascript testing] (https://www.npmjs.com/package/mocha)
*  [should for test assertions](https://www.npmjs.com/package/should)

# source code
         /
         /src
         /src/ios
         /src/ios/momapp
         /src/ios/kidapp
         /test

