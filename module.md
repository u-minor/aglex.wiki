# Using node module

aglex provides module interface.

```javascript
var fs = require('fs');
var yaml = require('js-yaml');

var config = yaml.safeLoad(fs.readFileSync('aglex.yml', 'utf8'));
var aglex = require('aglex')(config, 'info');
```

- [generateConfig](#generateconfig)
- [generateLambdaHandler](#generatelambdahandler)
- [updateLambda](#updatelambda)
- [addLambdaPermission](#addlambdapermission)
- [updateApi](#updateapi)
- [deployApi](#deployapi)
- [getApiStages](#getapistages)

## generateConfig

Generate aglex YAML configuration template.

`var str = aglex.generateConfig();`

#### params

nothing

#### returns

YAML config string

## generateLambdaHandler

Generate small handler code for lambda.

`var str = aglex.generateLambdaHandler(isCoffee);`

#### params

- bool *isCoffee* (optional): set `true` if you want get CoffeeScript version.

#### returns

Lambda handler code string

## updateLambda

Create or update lambda function.

`var promise = aglex.updateLambda(zipFile);`

#### params

- string *zipFile*: Lambda zip file path

#### returns

Promise object

## addLambdaPermission

Add `lambda:InvokeFunction` permission from API Gateway to the lambda function.

`var promise = aglex.addLambdaPermission();`

#### params

nothing

#### returns

Promise object

## updateApi

Create or update API of API Gateway.

`var promise = aglex.updateApi();`

#### params

nothing

#### returns

Promise object

## deployApi

Deploy API to stage.

`var promise = aglex.deployApi(desc, stage, stageDesc);`

#### params

- string *desc*: Description for deployment
- string *stage*: Stage name
- string *stageDesc*: Description for Stage

#### returns

Promise object

## getApiStages

Get list of stages.

`var promise = aglex.getApiStages();`

#### params

nothing

#### returns

Promise object which resolves with stages array.

```javascript
[
  {
    stageName: 'stage1',
    description: 'stage description1',
    invokeUrl: 'https://APIID.execute-api.REGION.amazonaws.com/stage1'
  },
  ...
]
```
