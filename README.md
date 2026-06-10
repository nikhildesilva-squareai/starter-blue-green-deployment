# Blue-Green Deployment

![Advanced](https://img.shields.io/badge/difficulty-advanced-EF4444) ![DevOps Engineering](https://img.shields.io/badge/course-DevOps%20Engineering-0056CE) ![18 hours](https://img.shields.io/badge/estimated-18h-lightgrey)

> **Square 1 AI** starter template — DevOps Engineering

## Overview

In this advanced project, you'll build a **Blue-Green Deployment** using AWS, Terraform, Docker. Implement zero-downtime deployments with blue-green strategy. This is a hands-on project where you'll write real code, solve real problems, and build something you can showcase in your portfolio.

This project is part of the **DevOps Engineering** course, where you'll automate infrastructure, build CI/CD pipelines, and manage production systems at scale.

## What You'll Learn

- Containerise applications with Docker and multi-stage builds
- Define infrastructure as code with Terraform modules
- Architect a production-ready system with scalability and maintainability in mind
- Write a comprehensive README with setup instructions, usage examples, and architecture overview

## Tech Stack

`AWS` `Terraform` `Docker` 

## Requirements

- [ ] Complete all milestones
- [ ] Deploy to GitHub
- [ ] Write README
- [ ] Pass AI code review

## Approach

Start with a working application locally. Write the Dockerfile and test it. Build the container orchestration configuration. Add monitoring and logging. Test failure scenarios. Document the setup and deployment process thoroughly.

## Milestones

### 1. Setup & Planning
Clone starter, set up environment, plan approach

### 2. Core Implementation
Build the main functionality

### 3. Testing & Polish
Add error handling, edge cases, tests

### 4. Deploy & Document
Deploy to GitHub, write docs, submit

## Deliverables

- Working application with all requirements implemented
- Clean, well-documented source code on GitHub
- README with setup instructions, screenshots, and usage guide
- Docker configuration for easy deployment
- Architecture decision document explaining key design choices

## Tips & Guidance

- Commit early and often — the AI reviewer can see your commit history and values incremental progress
- Write your README as you build, not at the end — it helps clarify your thinking
- Use `.dockerignore` to keep images small — exclude `node_modules`, `.git`, and test data
- Consider scalability: what would need to change if this had 10x the users?
- The AI reviewer checks for: code quality, error handling, documentation, and whether all requirements are met

## How You'll Be Evaluated

The AI reviewer will analyse your actual source code and evaluate:

- **Code quality**: clean, readable, well-structured code with proper naming conventions
- **Completeness**: all requirements are implemented and functional
- **Documentation**: README is comprehensive with setup instructions and usage examples
- **Error handling**: edge cases are handled gracefully, not with crashes
- **Architecture**: code is modular, extensible, and follows SOLID principles
- **Git history**: regular commits with meaningful messages showing progressive development

## Getting Started

```bash
# Clone this template
git clone https://github.com/nikhildesilva-squareai/starter-blue-green-deployment.git
cd starter-blue-green-deployment

# Build and run
docker-compose up --build
```

## Submission

1. Complete the project following all requirements above
2. Push your code to your own **public** GitHub repository
3. Go to [Square 1 AI](https://square1-tutor.vercel.app/projects) and submit your repo URL
4. Our AI will review your actual code and give you a score with line-level feedback

## Career Relevance

This project builds skills directly applicable to roles like: **DevOps Engineer, SRE, Platform Engineer**.

---

Built with [Square 1 AI](https://square1ai.com) | Learn. Build. Get Hired.
