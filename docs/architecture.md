# Architecture

## Overview
CareFlow AI is a serverless medical workflow application.

## Main flow
1. User signs in with Cognito.
2. Frontend sends GraphQL requests to AppSync.
3. AppSync triggers Python Lambda resolvers.
4. Lambda reads/writes data in DynamoDB.
5. Files are uploaded to S3 using presigned URLs.

## Core services
- Frontend: Next.js 14 + TypeScript
- API: AWS AppSync GraphQL
- Compute: AWS Lambda with Python
- Database: DynamoDB
- Auth: Cognito
- Storage: S3
- Infrastructure: Terraform