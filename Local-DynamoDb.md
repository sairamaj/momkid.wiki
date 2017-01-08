Dynamo db can be run completely locally and below are the steps (source code is [here](https://github.com/sairamaj/momkid/tree/master/src/localdynamodb) 

## Steps
* [download](http://dynamodb-local.s3-website-us-west-2.amazonaws.com/dynamodb_local_latest) the local dynamo db tool and unzip it
* start local dynamodb
  * _java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar_
* create a person table
  * _aws dynamodb create-table --table-name Person --attribute-definitions AttributeName=Id,AttributeType=S AttributeName=Name,AttributeType=S --key-schema AttributeName=Id,KeyType=HASH AttributeName=Name,KeyType=RANGE --provisioned-throughput ReadCapacityUnits=1,WriteCapacityUnits=1 --endpoint-url http://localhost:8000_
* add persons
  * _aws dynamodb put-item --table-name Person --item "{\"Name\": {\"S\":\"sai\"}, \"Id\": {\"S\": \"1\"}}" --endpoint-url http://localhost:8000_
  * _aws dynamodb put-item --table-name Person --item "{\"Name\": {\"S\":\"rama\"}, \"Id\": {\"S\": \"2\"}}" --endpoint-url http://localhost:8000_
* list persons
  * _aws dynamodb scan --table-name Person --endpoint-url http://localhost:8000_
* use javascript to list persons
```javascript
'use strict'
var AWS = require('aws-sdk')
AWS.config.update({
    region: 'us-west-2',
    endpoint: "http://localhost:8000"  // running against local database
})

var docClient = new AWS.DynamoDB.DocumentClient()
var params = {
    TableName: "Person"
}

docClient.scan(params, function(err,data){
    if(err){
        console.log(err)
    }else{
        console.log(data)
    }
})

```