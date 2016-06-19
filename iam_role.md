# Managing IAM Role

AWS Lambda function needs IAM role to execute.

You must prepare it before using **aglex**.

## Create IAM role

First, create `AssumeRolePolicy.json` which allows AssumeRole to Lambda.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

then, create new role `lambda-myapp` for Lambda function.

```command-line
$ aws iam create-role \
  --role-name lambda-myapp \
  --assume-role-policy-document file://AssumeRolePolicy.json
```

## Attach managed policies

Attach managed policy to the role.

`AWSLambdaExecute` is a useful basic policy which allows access to CloudWatch Logs and S3 objects.

```command-line
$ aws iam attach-role-policy \
  --role-name lambda-myapp \
  --policy-arn arn:aws:iam::aws:policy/AWSLambdaExecute
```

> You can add any managed policies you want.

## Attach custom inline policies (optional)

If you want to add more permissions, attach inline policies.

For example, create `InlinePolicy.json` which allows publish message to SNS Topic.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:*:*:*"
    }
  ]
}
```

then, attach to the lambda role.

```command-line
$ aws iam put-role-policy \
  --role-name lambda-myapp \
  --policy-name PublishSNS \
  --policy-document file://InlinePolicy.json
```
