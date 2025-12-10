✅ INTERNSHIP PROJECT — WEB APPLICATION WITH CI/CD PIPELINE
Vallamsetti Srinivas — Frontend Development & DevOps Integration
📌 Project Overview

This project was developed during my Web Development Internship, where I built a complete frontend application using Vite + JavaScript and implemented a CI/CD pipeline for automated building and deployment.

The goal of the project was to:

Develop a modern frontend UI

Containerize the application using Docker

Automate build & deployment using GitHub Actions

Understand CI/CD workflows in real-world development

🚀 Tech Stack
Frontend

Vite

JavaScript

HTML5 / CSS3

Node.js / npm

DevOps / Deployment

Docker

GitHub Actions

CI/CD pipeline

YAML-based automation

GitHub Container Registry (optional)

📁 Project Structure
/frontend
   ├── CI/                # CI/CD workflow files
   ├── vite-project/      # Main frontend application
   │      ├── public/
   │      ├── src/
   │      ├── index.html
   │      └── package.json
   |
├── Dockerfile            # Docker image config
├── package.json
└── README.md

⚙️ CI/CD Pipeline (GitHub Actions)

The CI/CD pipeline performs:

✔ 1. Install Dependencies
npm install

✔ 2. Run Build Script
npm run build

✔ 3. Create Production Build (Vite)

Outputs files into dist/ folder.

✔ 4. Docker Build + Push (Optional)

CI pipeline can build container images automatically.

✔ 5. Auto Deployment

Can deploy to:

GitHub Pages

Docker Hub

Any server with deployment keys

Your pipeline YAML (ci-cd.yml) handles:

Node setup

Cache optimization

Build steps

Docker workflows (if enabled)

🐳 Docker Support

The included Dockerfile helps run the application in a container.

Build Image
docker build -t internship-webapp .

Run Container
docker run -p 5173:5173 internship-webapp


This ensures consistent behavior across all environments.

🎯 Internship Learning Outcomes

During this internship, I worked on:

🔹 Frontend Development

UI design

Component structure

Routing & responsiveness

Code optimization

🔹 DevOps & Automation

Writing CI/CD workflows

Automating builds with GitHub Actions

Using Docker for containerization

Deployment-ready project setup

🔹 Version Control

Working with Git branching

Commit workflows

Collaborative project structure

📸 Screenshots

(Add screenshots of your UI pages, pipeline success logs, or Docker container running.)

Example:

/assets/screenshots/homepage.png
/assets/screenshots/pipeline-success.png

📞 Contact

Vallamsetti Srinivas
BTech CSE — Hindustan Institute of Technology & Science
📧 vallamsettisrinivas@gmail.com

📍 India

⭐ Summary

This repository represents my internship work, where I gained hands-on experience in:

Real-world frontend development

CI/CD pipelines

Docker-based deployment

GitHub workflow management
