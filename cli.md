# Using CLI

aglex provides CLI interface.

Simply run to get help message.

```command-line
$ aglex
```

> if you installed locally, run `node_modules/.bin/aglex`

- [generate commands](#generate-commands)
  - [generate config](#generate-config)
  - [generate lambda-handler](#generate-lambda-handler)
- [lambda commands](#lambda-commands)
  - [lambda update](#lambda-update)
  - [lambda add-permission](#lambda-add-permission)
- [apigateway commands](#apigateway-commands)
  - [apigateway update](#apigateway-update)
  - [apigateway deploy](#apigateway-deploy)
  - [apigateway stages](#apigateway-stages)

## generate commands

### generate config

Output aglex YAML configuration template to STDOUT.

> Please redirect output to any file you want.

```command-line
$ aglex generate config > aglex.yml
```

### generate lambda-handler

Output small handler code for lambda to STDOUT.

This code will be called from AWS Lambda Platform, construct fake HTTP request from Lambda event data, pass it to your Express web app.

```command-line
$ aglex generate lambda-handler > lambda.js
```

If you want to get CoffeScript version, run with `--coffee` option.

```command-line
$ aglex generate lambda-handler --coffee > src/lambda.coffee
```

## lambda commands

These commands need `--config` option with config file like below.

- **--config [YAMLFILE]**: YAML config file

```command-line
$ aglex --config aglex.yml lambda [SUBCOMMAND]
```

### lambda update

Create or update lambda function.

- **--zip [ZIPFILE]**: Lambda zip file

> Check if function already exists or not by function name

```command-line
$ aglex --config aglex.yml lambda update --zip [LAMBDA_ZIP]
```

### lambda add-permission

Add `lambda:InvokeFunction` permission from API Gateway to the lambda function.

> This command can use after lambda function creation.

```command-line
$ aglex --config aglex.yml lambda add-permission
```

## apigateway commands

These commands need `--config` option with config file like below.

- **--config [YAMLFILE]**: YAML config file

```command-line
$ aglex --config aglex.yml apigateway [SUBCOMMAND]
```

### apigateway update

Create or update API of API Gateway.

```command-line
$ aglex --config aglex.yml apigateway update
```

### apigateway deploy

Deploy API to stage.

- **--stage [NAME]**: stage name to deploy (if not found, create new stage)
- **--stagedesc [DESC]**: description of stage (optional)
- **--desc [DESC]**: description of deployment (optional)

```command-line
$ aglex --config aglex.yml apigateway deploy --stage dev
```

### apigateway stages

Get list of stages.

```command-line
$ aglex --config aglex.yml apigateway stages
```

You can get stage name, stage description, invoke URL like below.

```
dev: for development (https://APIID.execute-api.REGION.amazonaws.com/dev)
sb: for sandbox (https://APIID.execute-api.REGION.amazonaws.com/sb)
```
