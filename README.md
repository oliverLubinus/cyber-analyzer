
# CyberSec Analyzer

CyberSec Analyzer is a modern cybersecurity analysis tool that helps you assess Python code and cloud infrastructure for security vulnerabilities. It features a Next.js frontend for user interaction and a Python backend for code analysis, supporting both Azure and GCP environments.

## Features

- Upload and analyze Python code for security issues
- View detailed security findings and suggested fixes
- Infrastructure-as-Code (IaC) analysis for Azure and GCP (Terraform, YAML)
- Modern, user-friendly web interface (Next.js + React)
- Extensible backend for custom security checks

## Project Structure

- `frontend/` — Next.js web app for code upload and results display
- `cyber/backend/` — Python backend for code analysis and MCP server
- `terraform/` — Cloud infrastructure templates for Azure and GCP

## Getting Started (example)

1. Clone the repository.
2. Install dependencies in both `frontend` and `cyber/backend`.
3. Build docker image by building the Dockerfile
4. Ron docker container locally and open the app in the browser to check if its working
5. Set up a project on your preferred cloud provider
6. Setup Terraform for your project
7. Use terraform plan and apply to push it to your project

## Reference
Developed by Ed Donner for his course: https://www.udemy.com/course/generative-and-agentic-ai-in-production