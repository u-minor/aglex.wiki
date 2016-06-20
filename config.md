# Config file

Aglex uses YAML configuration file.

- [config block](#config-block)
  - [profile](#profile-optional)
  - [accessKeyId/secretAccessKey](#accesskeyid--secretaccesskey-optional)
  - [region](#region)
- [lambda block](#lambda-block)
  - [RoleName](#rolename)
- [apiGateway block](#apigateway-block)

You can get config template by using

- [CLI: generate config](./cli#generate-config)
- [Module: generateConfig](./module#generateconfig)

or directly access to [source](https://github.com/u-minor/aglex/blob/master/config/config.yml).

## config block

```yaml
config:
  ## Profile name for AWS CLI (see: AWS.SharedIniFileCredentials)
  # profile: prod

  ## You can also specify accessKeyId/secretAccessKey
  # accessKeyId: YOUR_AWS_ACCESS_KEY
  # secretAccessKey: YOUR_AWS_SECRET_KEY

  # Region name for AWS (e.g. us-east-1)
  region: us-east-1
```

This block defines AWS credentials and region information.

If there are no credential info, Aglex uses default profile (`~/.aws/credentials`)

### profile (optional)

Profile name for AWS credentials which defined in `~/.aws/credentials`.

**for assume-role user**

AWS SDK for JavaScript currently do not support `role_arn` in `~/.aws/config`, so you must set following info to your profile in `~/.aws/credentials` before using aglex.

- aws_access_key_id
- aws_secret_access_key
- aws_session_token

for more information, see http://docs.aws.amazon.com/cli/latest/reference/sts/assume-role.html

### accessKeyId / secretAccessKey (optional)

Access Key and Secret Access Key for AWS credentials.

### region

AWS region name for Lambda and API Gateway.

> LIMITATION: aglex creates Lambda and API Gateway in the same region.

## lambda block

```yaml
lambda:
  Handler: lambda.handler
  Runtime: nodejs4.3
  MemorySize: 128
  Timeout: 60
  FunctionName: YOUR_LAMBDA_FUNCTION_NAME
  Description: YOUR_LAMBDA_DESCRIPTION
  RoleName: YOUR_LAMBDA_EXECUTION_ROLE
```

Lambda function info to create / update.

Most of params are defined in AWS SDK. For more information, see [updateFunctionConfiguration](http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/Lambda.html#updateFunctionConfiguration-property)

### RoleName

IAM role name for Lambda.

Aglex will generate ARN and set to `Role` property, so you don't care about account id.

e.g. `lambda-myapp` -> `arn:aws:iam::ACCOUNTID:role/lambda-myapp`

## apiGateway block

```yaml
apiGateway:
  name: YOUR_API_NAME
  description: YOUR_API_DESCRIPTION

  ## Method template definitions for each httpMethod
  methodDefinitions:
    _DEFAULT_:
      request:
        type: Lambda
      responses:
        200:
          responseHeaders: &defaultHeaders
            Access-Control-Allow-Origin: "'*'"
    OPTIONS:
      request:
        type: MOCK
        requestTemplates:
          application/json: '{"statusCode": 200}'
      responses:
        200:
          responseHeaders:
            <<: *defaultHeaders
            Access-Control-Max-Age: "'86400'"
            Access-Control-Allow-Headers: "'Origin, Authorization, Accept, Content-Type'"
            Access-Control-Allow-Methods: "'POST, GET, PUT, DELETE, OPTIONS'"

  ## API resources
  resources:
    /path/to/static/endpoint:
      - GET
    /path/to/dynamic/endpoint/{param}:
      - GET
      - PUT
      - OPTIONS
```

API Gateway info to create / update.

### name

The name of the RestApi.

### description

The description of the RestApi.

### methodDefinitions

The method definitions for each HTTP method.
This definition name will be used at `resources` below.

It is enough to define 2 methods `OPTIONS` and `_DEFAULT_` for most of us.

`_DEFAULT_` is the fallback method to be used when cannot find method name in the definitions.

```yaml
_DEFAULT_:
  request:
    type: Lambda
  responses:
    200:
      responseHeaders: &defaultHeaders
        Access-Control-Allow-Origin: "'*'"
```

Please refer [Method definitions](method_definitions) for detail information.

### resources

The resource definitions for each API endpoint.

If you define endpoint path with HTTP methods array,

```yaml
/path/to/static/endpoint:
  - GET
```

Aglex expands it to object automatically by referring method definitions.

```yaml
/path/to/static/endpoint:
  GET:
    request:
      type: Lambda
    responses:
      200:
        responseHeaders: &defaultHeaders
          Access-Control-Allow-Origin: "'*'"
```

If you want to use path parameters, embed `{some_name}` to your endpoint.

```yaml
/users/{user_id}/resources/{resource_id}:
  - GET
```
