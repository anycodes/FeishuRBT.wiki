## 概述

本文档介绍如何使用Dify平台创建一个智能AI Agent，通过调用AWS Lambda函数来执行AWS CLI命令，实现AWS资源查询、Support案例创建等功能。

## 架构图

```mermaid
graph TB
    A[用户] --> B[Dify AI Agent]
    B --> C[大语言模型<br/>GPT-4/Claude等]
    C --> D[Function Calling]
    D --> E[API Gateway]
    E --> F[AWS Lambda Function]
    F --> G[AWS CLI]
    G --> H[AWS Services]
    
    H --> I[S3]
    H --> J[EC2]
    H --> K[Support]
    H --> L[IAM]
    H --> M[其他AWS服务]
    
    F --> N[IAM Role<br/>权限控制]
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style F fill:#fff3e0
    style G fill:#e8f5e8
    style H fill:#fff8e1
```

## 系统组件

### 1. 前端交互层
- **Dify AI Agent**: 处理用户自然语言输入
- **大语言模型**: 理解用户意图并调用相应功能

### 2. API网关层
- **API Gateway**: 提供HTTP接口，处理认证和限流
- **Lambda函数**: 执行AWS CLI命令的核心组件

### 3. AWS服务层
- **AWS CLI**: 与各种AWS服务交互
- **IAM角色**: 控制访问权限

## 实施步骤

### Step 1: 创建Lambda函数

#### 1.1 函数代码 (lambda_function.py)

```python
import json
import subprocess
import os
import urllib.request
import zipfile
import shutil

def lambda_handler(event, context):
    """
    AWS CLI代理函数
    注意：此代码仅供测试使用，生产环境需要优化
    """
    try:
        # 解析请求
        body = json.loads(event['body']) if isinstance(event.get('body'), str) else event.get('body', {})
        command = body.get('command', '')
        
        if not command:
            return {
                'statusCode': 400,
                'body': json.dumps({'error': 'No command provided'})
            }
        
        # 检查AWS CLI是否存在
        cli_path = "/tmp/aws-cli/aws-cli/aws"
        
        if not os.path.exists(cli_path):
            print("Installing AWS CLI...")
            
            # 下载AWS CLI
            urllib.request.urlretrieve(
                "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip", 
                "/tmp/awscliv2.zip"
            )
            
            # 解压
            with zipfile.ZipFile("/tmp/awscliv2.zip", 'r') as zip_ref:
                zip_ref.extractall("/tmp")
            
            # 设置权限并安装
            os.chmod("/tmp/aws/install", 0o755)
            
            # 创建安装目录
            os.makedirs("/tmp/aws-cli/aws-cli", exist_ok=True)
            
            # 执行安装
            subprocess.run([
                "/tmp/aws/install",
                "--bin-dir", "/tmp/aws-cli/aws-cli",
                "--install-dir", "/tmp/aws-cli/aws-cli"
            ], check=True)
            
            # 设置CLI可执行权限
            os.chmod(cli_path, 0o755)
            
            # 清理
            os.remove("/tmp/awscliv2.zip")
            shutil.rmtree("/tmp/aws", ignore_errors=True)
            
            print("AWS CLI installed successfully")
        
        # 替换命令中的aws
        if command.startswith('aws '):
            command = command.replace('aws ', f'{cli_path} ', 1)
        
        # 执行命令
        result = subprocess.run(
            command,
            shell=True,
            capture_output=True,
            text=True,
            timeout=30
        )
        
        return {
            'statusCode': 200,
            'headers': {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            'body': json.dumps({
                'stdout': result.stdout,
                'stderr': result.stderr,
                'returncode': result.returncode,
                'command': command
            })
        }
        
    except Exception as e:
        print(f"Error: {str(e)}")
        return {
            'statusCode': 500,
            'body': json.dumps({'error': str(e)})
        }
```

#### 1.2 部署Lambda函数

```bash
#!/bin/bash
# deploy-lambda.sh

# 创建部署包
zip lambda-function.zip lambda_function.py

# 创建IAM角色
aws iam create-role --role-name lambda-aws-cli-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "lambda.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# 添加基础执行权限
aws iam attach-role-policy --role-name lambda-aws-cli-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# 添加AWS服务权限（测试环境）
aws iam attach-role-policy --role-name lambda-aws-cli-role \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# 创建Lambda函数
aws lambda create-function \
  --function-name aws-cli-agent \
  --runtime python3.9 \
  --role arn:aws:iam::$(aws sts get-caller-identity --query Account --output text):role/lambda-aws-cli-role \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://lambda-function.zip \
  --timeout 60 \
  --memory-size 512

echo "Lambda函数部署完成！"
```

### Step 2: 创建API Gateway

```bash
#!/bin/bash
# create-api-gateway.sh

# 创建REST API
API_ID=$(aws apigateway create-rest-api \
  --name aws-cli-agent-api \
  --description "AWS CLI Agent API" \
  --query 'id' --output text)

# 获取根资源ID
ROOT_RESOURCE_ID=$(aws apigateway get-resources \
  --rest-api-id $API_ID \
  --query 'items[?path==`/`].id' --output text)

# 创建资源
RESOURCE_ID=$(aws apigateway create-resource \
  --rest-api-id $API_ID \
  --parent-id $ROOT_RESOURCE_ID \
  --path-part execute \
  --query 'id' --output text)

# 创建POST方法
aws apigateway put-method \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method POST \
  --authorization-type NONE

# 配置集成
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=$(aws configure get region)

aws apigateway put-integration \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method POST \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri arn:aws:apigateway:$REGION:lambda:path/2015-03-31/functions/arn:aws:lambda:$REGION:$ACCOUNT_ID:function:aws-cli-agent/invocations

# 添加Lambda调用权限
aws lambda add-permission \
  --function-name aws-cli-agent \
  --statement-id apigateway-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$REGION:$ACCOUNT_ID:$API_ID/*/*"

# 部署API
aws apigateway create-deployment \
  --rest-api-id $API_ID \
  --stage-name prod

echo "API Gateway URL: https://$API_ID.execute-api.$REGION.amazonaws.com/prod/execute"
```

### Step 3: 在Dify中创建Agent

#### 3.1 创建工具函数

在Dify中创建自定义工具，配置如下：

**工具名称**: `aws_cli_executor`

**工具描述**: 执行AWS CLI命令来查询AWS资源或创建Support案例

**API配置**:
```json
{
  "openapi": "3.0.0",
  "info": {
    "title": "AWS CLI Agent",
    "version": "1.0.0"
  },
  "servers": [
    {
      "url": "https://your-api-id.execute-api.region.amazonaws.com/prod"
    }
  ],
  "paths": {
    "/execute": {
      "post": {
        "summary": "Execute AWS CLI command",
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "command": {
                    "type": "string",
                    "description": "AWS CLI command to execute"
                  }
                },
                "required": ["command"]
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Command execution result",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "stdout": {"type": "string"},
                    "stderr": {"type": "string"},
                    "returncode": {"type": "integer"}
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

#### 3.2 配置Agent提示词

```markdown
你是一个AWS云服务管理助手，可以帮助用户查询AWS资源和创建Support案例。

## 可用功能：
1. 查询AWS资源（S3存储桶、EC2实例、RDS数据库等）
2. 创建AWS Support案例
3. 查看用户权限和账户信息
4. 获取AWS服务状态

## 使用说明：
- 当用户询问AWS资源时，使用aws_cli_executor工具执行相应的AWS CLI命令
- 只执行查询类命令，不执行任何修改或删除操作
- 为用户提供清晰、结构化的信息展示

## 常用命令示例：
- 列出S3存储桶：`aws s3 ls`
- 查询EC2实例：`aws ec2 describe-instances`
- 查询RDS实例：`aws rds describe-db-instances`
- 创建Support案例：`aws support create-case --subject "标题" --service-code "服务代码" --severity-code "严重程度" --category-code "分类" --communication-body "详细描述"`

请根据用户的需求选择合适的命令执行。
```

### Step 4: 使用示例

#### 4.1 查询AWS资源

**用户**: "帮我查看一下我的S3存储桶"

**Agent**: 我来帮您查询S3存储桶列表。

*调用工具*: `aws_cli_executor`
*参数*: `{"command": "aws s3 ls"}`

**返回结果展示**:
```
您的S3存储桶列表：
- my-app-bucket
- backup-data-bucket  
- logs-storage-bucket
```

#### 4.2 创建Support案例

**用户**: "我的EC2实例无法启动，帮我创建一个技术支持案例"

**Agent**: 我来帮您创建一个EC2相关的技术支持案例。

*调用工具*: `aws_cli_executor`
*参数*: 
```json
{
  "command": "aws support create-case --subject 'EC2实例启动失败' --service-code 'amazon-ec2' --severity-code 'normal' --category-code 'instance-issue' --communication-body '用户报告EC2实例无法正常启动，需要技术支持协助排查问题。'"
}
```

## 生产环境优化建议

### 🔒 安全优化

#### 1. 权限最小化原则
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject",
        "ec2:Describe*",
        "rds:Describe*",
        "support:DescribeCases",
        "support:CreateCase",
        "sts:GetCallerIdentity"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": [
        "*:Delete*",
        "*:Terminate*",
        "*:Stop*",
        "ec2:ModifyInstance*",
        "rds:ModifyDBInstance"
      ],
      "Resource": "*"
    }
  ]
}
```

#### 2. API访问控制
- 使用API Key认证
- 实施IP白名单
- 添加速率限制

### ⚡ 性能优化

#### 1. 使用Lambda Layer
```bash
# 创建AWS CLI Layer避免每次下载
mkdir aws-cli-layer
cd aws-cli-layer
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
./aws/install --bin-dir ./aws-cli --install-dir ./aws-cli
zip -r aws-cli-layer.zip aws-cli/

aws lambda publish-layer-version \
  --layer-name aws-cli-layer \
  --zip-file fileb://aws-cli-layer.zip \
  --compatible-runtimes python3.9
```

#### 2. 预热机制
```python
# 添加预热逻辑
def lambda_handler(event, context):
    # 预热请求处理
    if event.get('source') == 'aws.events':
        return {'statusCode': 200, 'body': 'warmed'}
    
    # 正常请求处理
    # ... 现有代码
```

### 📊 监控和日志

#### 1. CloudWatch监控
```bash
# 创建CloudWatch告警
aws cloudwatch put-metric-alarm \
  --alarm-name "AWS-CLI-Agent-Errors" \
  --alarm-description "AWS CLI Agent error rate" \
  --metric-name Errors \
  --namespace AWS/Lambda \
  --statistic Sum \
  --period 300 \
  --threshold 5 \
  --comparison-operator GreaterThanThreshold
```

#### 2. 结构化日志
```python
import logging
import json

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    logger.info(json.dumps({
        'event_type': 'command_execution',
        'command': command,
        'user_id': event.get('requestContext', {}).get('identity', {}).get('sourceIp'),
        'execution_time': execution_time
    }))
```

## 部署清单

- [ ] 创建IAM角色和策略
- [ ] 部署Lambda函数
- [ ] 配置API Gateway
- [ ] 创建Lambda Layer（生产环境）
- [ ] 在Dify中配置Agent
- [ ] 设置监控和告警
- [ ] 测试所有功能
- [ ] 文档化使用流程

## 注意事项

⚠️ **重要提醒**：
1. 本示例代码仅供测试使用
2. 生产环境必须使用Layer避免重复下载
3. 严格控制IAM权限，禁止危险操作
4. 添加详细的日志和监控
5. 定期更新AWS CLI版本
6. 实施适当的错误处理和重试机制

通过以上配置，您就可以在Dify中创建一个功能完整的AWS管理助手，帮助用户通过自然语言进行AWS资源管理和Support案例创建。