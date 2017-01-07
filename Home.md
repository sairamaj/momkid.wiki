# Overview
momkid is a project for trying to learn aws features(as new aws developer). Sample application is a interaction between 2 ios apps through aws infrastructure.If you are familiar with aws and its infrastructure this may not be useful and may seem not much in this sample.

momkid is application which help connecting mom and his/her kid. At present the only option is communicating regarding their afterschool food options.

# What you need to use this sample
* Mac computer to do ios application ( this is optional and used only as client to RestApi hosted in aws)
* If you want to download this sample on a ios device then you need a ios developer account which will cost you $100 per year ( you can use simulator from XCode for major functionality except push notifications does not work in simulator)
* aws account which you can signup for free for a year ( you may incur some costs based on your experimentation as you may cross some free limits. for example [CodePipeline](https://aws.amazon.com/codepipeline/) is free for one pipeline and each additional one costs a $1 per month and not knowing this I had $10 cost at one time :) )
* For Node.js IDE you can use [Clould 9](https://c9.io) 
 
# Goals
* As a new to aws enviornment, experiment with aws and get a sample application from end to end ( from source code check-in to application deployment)
* Use less code and more aws features
* No authentication and not much error handle ( aws default handler is pretty good with and can log good information [CloudWatch] (https://aws.amazon.com/cloudwatch/) logs

# Technology
* swift 3.0 for ios development
* javascript (node.js) for server development

# Application
## architecture
[[https://github.com/sairamaj/momkid/blob/master/archtecturediagram.png|alt=architecture]]
 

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
*  aws-sdk
*  [standard for javascript standards] (https://www.npmjs.com/package/standard)
*  aws cli
*  aws console

# source code
         /
         /src                    source root
         /src/server             server side code  (Javascript)
         /src/client             client side code root
         /src/client/ios         ios app code root
         /src/client/ios/momapp  momapp source code (swift)
         /src/client/ios/kidapp  kidapp source code (swift)
         /test                   integration test (javascript mocha test cases)
         /test/manual            manual testing of Rest Api
# Development
## Server 
### Dynamo Db
[dynamodb](https://aws.amazon.com/dynamodb/) is NoSQL database in aws. 
following tables were used in this app.
<table>   
   <tr>
      <td>menuitem</td>
   </tr>
   </tr>
      <td></td>
      <td>name</td>
      <td>menu item name</td>
      <td>key</td>
   </tr>
   <tr>
      <td>order</td>
   </tr>
   <tr>
      <td></td>
      <td>confirmationId</td>
      <td>order confirmation id</td>
      <td>key</td>
   </tr>

   <tr>
      <td></td>
      <td>menuitem</td>
      <td>menu item ordered</td>
      <td></td>
   </tr>

   <tr>
      <td></td>
      <td>date</td>
      <td>date and time ordered</td>
      <td></td>
   </tr>

</table>
dynamodb can be tested [locally]
  (https://aws.amazon.com/about-aws/whats-new/2013/09/12/amazon-dynamodb-local/) (without aws account) and when everything is ready one can point the url to aws cloud.
#####    steps:
*       develop locally using local test tool provided by aws   
*       if good then point url to cloud and now things should work in clould
*       automate these steps using [clouldformation](https://aws.amazon.com/cloudformation/) ( more on this below)  


### Lambda
[lambda](https://aws.amazon.com/lambda/) 
is code which will be run somewhere(you don't care and this is what makes serverless) following functions were used in this app
<table>
  <tr>
    <td>addMenuItem</td>
    <td>adds a menu item</td>
  </tr>
  <tr>
    <td>removeMenuItem</td>
    <td>removes a menu item</td>
  </tr>
  <tr>
    <td>getMenuItems</td>
    <td>gets menuitems</td>
  </tr>
  <tr>
    <td>addOrder</td>
    <td>adds a order</td>
  </tr>
  <tr>
    <td>getOrders</td>
    <td>gets existing orders</td>
  </tr>
     
</table>
				
these lambda functions will be attached to api gateway to be executed for REST api.
##### steps:
*          create manually functions in aws console
*          test through aws console
*          automate using [clouldformation](https://aws.amazon.com/cloudformation/) ( more on this below)  

### Api Gateway

[api gateway](https://aws.amazon.com/api-gateway/) is where Rest Apis will be created.
following are the RestApi used in this app.
<table>   
   <tr>
      <td>/menuitem</td>
      <td>GET</td>
      <td></td>
      <td>gets menu items</td>
   </tr>
   <tr>
      <td>/menuitem</td>
      <td>POST</td>
      <td>pay load: { "name": "Pasta"}</td>
      <td>adds menu items</td>
   </tr>
   <tr>
      <td>/menuitem</td>
      <td>DELETE</td>
      <td>/{menuItem}</td>
      <td>removes menu items</td>
   </tr>
   <tr>
      <td>/orders</td>
      <td>GET</td>
      <td></td>
      <td>gets current orders</td>
   </tr>
   <tr>
      <td>/orders</td>
      <td>POST</td>
      <td>pay load: {"menuitem": "Pasta"}</td>
      <td>adds a order with menu item</td>
   </tr>
   </tr>
</table>

while creating api Gateway choose as lambda in integration.
#####    steps:
*          create manually and connect lambda
*          test through console
*          deploy through console ( important as without this the url is not available outside)
*          test through the desktop (using curl or any other client tool)
*          automate these through [clouldformation](https://aws.amazon.com/cloudformation/) ( more on this below)  

### SNS

[simple notification service](https://aws.amazon.com/sns/faqs/) is notification service capable of pusing notifications(email, push notificaitons, sms)

2 topics( a topic is collection of endpoints(push notifications)) were created one for _momkid_ ios app push notification and another for _momkid_ push notification )

From lambda code (addMenuItem.js,removeMenuItem.js,addOrder.js) sns notifications sent using aws-sdk api.
<table>
    <tr>
        <td>addMenuItem</td>
        <td>notification to kidapp</td>
    </tr>
    <tr>
        <td>removeMenuItem</td>
        <td>notification to kidapp</td>
    </tr>
    <tr>
        <td>addOrder</td>
        <td>notification to momapp</td>
    </tr>
</table>

#####    steps:
* get device ids for both ios devices (2 devices used one for momapp and another one for kidapp). Device id for ios devices can be obtained by following [here](https://community.pushwoosh.com/questions/243/how-can-i-find-what-is-my-device-token)
* through console add application 
* through console add topic
* test from console
* currently these steps were not automated but can done easily by using clouldformation

### CloudFormation
### Codepipeline

## Client
### ios push notifications
### momapp
### kidapp

# Some things I learned along the way
* start everything with aws console and then use aws cli tool to automate 
* test individual items (like lambda, gateway, dynamo db) in console as they have test feature 
* aws documentation is prety good
* aws free account is not really free as with experimentation you may cross free limits (enable alerts on billing to be notify)
* having worked on windows where things are case insensitive but in aws world where i used ubuntu for build I have to be careful using proper case.
* also on the same lines the backslash (\) and forward slash(/) work in windows but does not in aws world ( I have to use / for file paths)

# Resources
while learning found very useful blogs
* [Continuous Deployment for Serverless Applications] (https://aws.amazon.com/it/blogs/compute/category/amazon-api-gateway/?nc1=h_ls)
* [Introducing Simplified Serverless Application Deployment and Management] (https://aws.amazon.com/blogs/compute/introducing-simplified-serverless-application-deplyoment-and-management/)



