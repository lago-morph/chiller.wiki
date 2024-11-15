Playing around with using a remote provider for Terraform.

# Create S3 bucket and DynamoDB table
```
export S3B=twinkiestatebucket-`openssl rand -hex 10`
export DDBNAME=terraformstatelock
export DDBKEY=LockID
export REGION=`aws configure get region`
aws s3 mb s3://$S3B
aws dynamodb create-table \
  --table-name $DDBNAME \
  --key-schema AttributeName=$DDBKEY,KeyType=HASH \
  --attribute-definitions AttributeName=$DDBKEY,AttributeType=S \
  --billing-mode PAY_PER_REQUEST
```
```
cat <<EOF > backend.tf
terraform {
  backend "s3"{
    bucket                 = "$S3B"
    region                 = "$REGION"
    key                    = "backend.tfstate"
    dynamodb_table         = "$DDBNAME"
  }
}
EOF
terraform fmt
```