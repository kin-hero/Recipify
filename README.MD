# Recipify: A Decoupled, Scalable Full-Stack Application

This is the central **Project Hub** for the Recipify application. This project is a complete, cloud-native system built with a modern, decoupled architecture.

The application's source code is split into two separate repositories: a Next.js frontend and a serverless Fastify backend.

## Links

- **Live Demo**: [https://recipify.keanesetiawan.com](https://recipify.keanesetiawan.com)
- **Full Professional Case Study**: [https://keanesetiawan.com/projects/recipify](https://keanesetiawan.com/projects/recipify)

## v2 Scalable Architecture

This diagram shows the complete, production-grade system architecture, designed for scalability, resilience, and performance.

![Recipify Architecture Diagram](https://personal-portfolio-images.keanesetiawan.com/case-study/architecture-diagram/recipify-v2.png)

## Code Repositories

You can find the complete source code for each service in its dedicated repository:

### 1. [Frontend (Recipify-UI)](https://github.com/kin-hero/cooking-ui)

The complete client-side application built with Next.js, React, and TypeScript. It is hosted on AWS Amplify for a fully-managed CI/CD pipeline and global CDN.

### 2. [Backend (Recipify-API)](https://github.com/kin-hero/cooking-api)

The high-performance, serverless backend built with Fastify, TypeScript, and Prisma. It is deployed on AWS Lambda via the Serverless Framework and is responsible for all business logic, database operations, and authentication.

## Core Technologies

This project leverages a modern, serverless-first tech stack:

### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS
- AWS Amplify

### Backend
- Node.js
- Fastify
- Serverless Framework
- AWS Lambda

### Infrastructure & Services
- **Database**: PostgreSQL (SupaBase), Prisma ORM
- **File Storage**: AWS S3 
- **CDN**: AWS CloudFront
- **Email**: AWS SES
- **API**: AWS API Gateway
- **Github Actions**: Automated testing and building