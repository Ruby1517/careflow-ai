# CareFlow AI

CareFlow AI is a serverless full-stack medical workflow application built to demonstrate production-style engineering with:

- Next.js 14
- TypeScript
- Python AWS Lambda
- GraphQL AppSync
- DynamoDB
- S3
- Cognito
- Terraform
- GitHub Actions

## Project Goals
- Secure authentication
- Patient and visit management
- File uploads to S3
- AI-generated visit summaries
- Infrastructure as code
- CI/CD automation

## Architecture
Frontend (Next.js) -> AppSync GraphQL -> AWS Lambda -> DynamoDB / S3 / Cognito

## Project Structure
- `frontend/` Next.js application
- `backend/` Lambda handlers and shared Python services
- `infra/` Terraform infrastructure
- `docs/` architecture and planning notes