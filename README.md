# Terraform AWS Lambda Function Module - Step by Step Guide

## 🧩 STEP 1 — The Module Call (Your Main Project)

```hcl
module "lambda" {
  source        = "./terraform-aws-lambda-function"
  function_name = "my-serverless-app"
  runtime       = "python3.11"
  handler       = "index.handler"
  timeout       = 10
}
```

This block means:

🗣 "Terraform, go inside that folder (terraform-aws-lambda-function) and build everything needed for a Lambda."

You are passing settings (variables) into the module.

| Line | Meaning |
|------|---------|
| source | Where the module lives |
| function_name | The Lambda's name in AWS |
| runtime | Language environment |
| handler | Which function to run |
| timeout | Max execution time |

## 🧠 STEP 2 — What is a Handler?

You wrote:

```python
def handler(event, context):
    return {
        "statusCode": 200,
        "body": "Hello from Terraform Lambda 🚀"
    }
```

Lambda always looks for:

```
file_name.function_name
```

You set:

```hcl
handler = "index.handler"
```

So AWS reads:

| Part | Meaning |
|------|---------|
| index | filename → index.py |
| handler | function inside that file |

So AWS runs:

```python
handler(event, context)
```

## 🔐 STEP 3 — IAM Role Creation

Inside the module Terraform creates:

```hcl
resource "aws_iam_role" "lambda_role" {
  name = "${var.function_name}-lambda-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "lambda.amazonaws.com"
        }
      }
    ]
  })

  tags = {
    Name = "${var.function_name}-lambda-role"
  }
}
```

This is permission identity for Lambda.

Without this role, Lambda cannot:

- ❌ Write logs
- ❌ Access AWS services

## 📎 STEP 4 — Policy Attachment

```hcl
resource "aws_iam_role_policy_attachment" "lambda_logs" {
  role       = aws_iam_role.lambda_role.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}
```

This policy allows:

📝 Writing logs to CloudWatch

Without this, your function runs but you see no logs (big beginner problem).

## 📊 STEP 5 — Log Group

```hcl
resource "aws_cloudwatch_log_group" "lambda" {
  name              = "/aws/lambda/${var.function_name}"
  retention_in_days = 7
}
```

This is where logs go when your function runs.

Terraform creates it so logs don't fail.

## ⚙️ STEP 6 — Lambda Function Resource

```hcl
resource "aws_lambda_function" "lambda" {
  filename         = "lambda.zip"
  function_name    = var.function_name
  role            = aws_iam_role.lambda_role.arn
  handler         = var.handler
  runtime         = var.runtime
  timeout         = var.timeout
  source_code_hash = data.archive_file.lambda_zip.output_base64sha256

  depends_on = [
    aws_iam_role_policy_attachment.lambda_logs,
    aws_cloudwatch_log_group.lambda
  ]
}
```

This is the main part.

Terraform tells AWS:

| Setting | What happens |
|---------|--------------|
| function_name | AWS name |
| role | IAM permissions |
| runtime | Python 3.11 environment |
| handler | Entry function |
| timeout | Max runtime |
| filename | Upload code zip |
| source_code_hash | Detect changes |

### Why source_code_hash matters 🔥

If your code changes:

1. Terraform sees new hash
2. → updates Lambda automatically

That's DevOps automation.

## 📦 STEP 7 — Code Upload

```hcl
data "archive_file" "lambda_zip" {
  type        = "zip"
  source_file = "${path.module}/index.py"
  output_path = "${path.module}/lambda.zip"
}
```

Terraform uploads your zip to AWS.

Inside that zip:

```
index.py
```

AWS unzips and runs your handler.

## 📤 STEP 8 — Outputs

```hcl
output "function_arn" {
  description = "Lambda function ARN"
  value       = aws_lambda_function.lambda.arn
}

output "function_name" {
  description = "Lambda function name"
  value       = aws_lambda_function.lambda.function_name
}

output "role_arn" {
  description = "IAM role ARN"
  value       = aws_iam_role.lambda_role.arn
}

output "log_group_name" {
  description = "CloudWatch log group name"
  value       = aws_cloudwatch_log_group.lambda.name
}
```

After apply, Terraform gives:

| Output | Why useful |
|--------|------------|
| function_arn | To connect API Gateway |
| function_name | Reference later |
| role_arn | Add more permissions later |
| log_group_name | View logs |

## 🔄 FULL FLOW

```
Terraform creates IAM role
    ↓
Attaches logging policy
    ↓
Creates log group
    ↓
Uploads code zip
    ↓
Creates Lambda function
    ↓
Lambda is ready to run
```

## 🎯 When Lambda Runs

Event comes in → AWS does:

1. Start Python 3.11
2. Load index.py
3. Run handler(event, context)
4. Return result

Your response:

```json
{
  "statusCode": 200,
  "body": "Hello from Terraform Lambda 🚀"
}
```

## 🧠 Big Difference vs EC2

| EC2 | Lambda |
|-----|--------|
| You manage server | AWS manages everything |
| Always running | Runs only when needed |
| Pay for uptime | Pay per execution |

## ✅ You just built serverless infrastructure as code 💪

That's Cloud Engineer level.

## 📋 Complete Module Structure

```
terraform-aws-lambda-function/
├── providers.tf           # AWS provider
├── variables.tf           # Input variables
├── main.tf               # Lambda and IAM resources
├── outputs.tf            # Output values
├── index.py              # Lambda code
└── README.md             # Documentation
```

## 📝 Lambda Code Example (index.py)

```python
import json

def handler(event, context):
    """
    Lambda handler function
    """
    print(f"Received event: {json.dumps(event)}")
    
    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json"
        },
        "body": json.dumps({
            "message": "Hello from Terraform Lambda 🚀",
            "function_name": context.function_name,
            "request_id": context.aws_request_id
        })
    }
```

## 📝 Variables

```hcl
variable "function_name" {
  description = "Lambda function name"
  type        = string
}

variable "runtime" {
  description = "Lambda runtime"
  type        = string
  default     = "python3.11"
}

variable "handler" {
  description = "Lambda handler"
  type        = string
  default     = "index.handler"
}

variable "timeout" {
  description = "Lambda timeout in seconds"
  type        = number
  default     = 10
}

variable "memory_size" {
  description = "Lambda memory size in MB"
  type        = number
  default     = 128
}

variable "student_name" {
  description = "Student's GitHub username"
  type        = string
}
```

## 🧠 Key Concepts to Remember

### 1. **Lambda = Serverless Function**
- No server management
- Pay per execution
- Auto-scaling built-in

### 2. **Handler = Entry Point**
- Function AWS calls
- Receives event and context
- Returns response

### 3. **IAM Role = Permissions**
- What Lambda can do
- Least privilege principle
- Service-based trust

### 4. **Runtime = Language Environment**
- Python, Node.js, Java, etc.
- Managed by AWS
- Version-specific

### 5. **Log Group = Logging Destination**
- CloudWatch integration
- Automatic log creation
- Retention policies

### 6. **Source Code Hash = Change Detection**
- Automatic updates
- Infrastructure as code
- Deploy with confidence

## ⚠️ Common Mistakes to Avoid

1. **Wrong Handler Path**
   - `file.function` not `file.py.function`
   - Case sensitivity matters

2. **Missing IAM Permissions**
   - Functions fail silently
   - Always include logging policy

3. **Timeout Too Short**
   - Functions get killed mid-execution
   - Start with higher timeout, optimize later

4. **Incorrect Runtime**
   - Code won't execute
   - Match runtime to your code

5. **Forgotten Dependencies**
   - Python packages need packaging
   - Use layers for large dependencies

## 🔍 Troubleshooting Commands

```bash
# Check Lambda function
aws lambda get-function --function-name my-serverless-app

# Test Lambda invocation
aws lambda invoke \
  --function-name my-serverless-app \
  --payload '{}' \
  response.json

# View logs
aws logs describe-log-groups --log-group-name-prefix "/aws/lambda/"

# Stream logs
aws logs tail /aws/lambda/my-serverless-app --follow

# Check IAM role
aws iam get-role --role-name my-serverless-app-lambda-role
```

## 🚀 Next Step That Makes This Powerful

👉 **Connect it to API Gateway so it becomes a real API.**

```hcl
resource "aws_apigatewayv2_api" "lambda" {
  name          = "serverless-api"
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_integration" "lambda" {
  api_id           = aws_apigatewayv2_api.lambda.id
  integration_type = "AWS_PROXY"
  integration_uri  = module.lambda.function_arn
}

resource "aws_apigatewayv2_route" "default" {
  api_id    = aws_apigatewayv2_api.lambda.id
  route_key = "ANY /{proxy+}"
  target    = "integrations/${aws_apigatewayv2_integration.lambda.id}"
}
```

This creates:
- HTTP endpoint URL
- Automatic Lambda invocation
- Full REST API experience

## 💡 Pro Tips

- Use environment variables for configuration
- Enable dead-letter queues for failed executions
- Monitor with CloudWatch metrics
- Use X-Ray for distributed tracing
- Test locally with SAM CLI before deploying
- Keep functions small and focused
- Use versioning for production deployments

## 🎯 Use Cases for Lambda

1. **Web APIs** - REST endpoints
2. **Data Processing** - ETL jobs
3. **Image Processing** - Thumbnail generation
4. **Scheduled Jobs** - CRON tasks
5. **File Processing** - S3 triggers
6. **Chatbots** - Message handling
7. **IoT Data** - Device processing

## 🏆 Lambda Benefits

✅ **Serverless** - No server management  
✅ **Scalable** - Auto-scales from 0 to millions  
✅ **Cost-effective** - Pay per use  
✅ **Fast** - Millisecond startup  
✅ **Integrated** - 200+ AWS service integrations  
✅ **Secure** - IAM-based permissions  
✅ **Global** - Deploy in any region  
✅ **Versioned** - Safe deployments  

You just built modern cloud infrastructure! This is the foundation of serverless applications.
