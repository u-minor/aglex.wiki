# Method definitions

## request

The definition for Integration Request and Method Request.

If `type` is `Lambda`, aglex expands the definition like below.

```yaml
request:
  type: AWS
  integrationHttpMethod: POST
  uri: 'arn:aws:apigateway:{REGION}:lambda:path/2015-03-31/functions/{LAMBDA_FUNC_ARN}/invocations'
  requestTemplates:
    'application/json': '{MAPPING_TEMPLATE}'
```

or else, use definition as is.

```yaml
request:
  type: MOCK
  requestTemplates:
    application/json: '{"statusCode": 200}'
```
