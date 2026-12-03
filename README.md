# CaseForge AI

**AI-powered platform that turns software requirements into ISTQB-based test cases.**

CaseForge AI analyzes software requirements and generates test cases using Large Language Models (Google Gemini) and standard ISTQB test design techniques. It supports the whole testing workflow: requirement analysis, test case generation, traceability, expert review, and automated smart contract generation.

> Graduation project, B.Sc. in Software Engineering, AASTMT (team of 5).

## Key Features

- **Requirement analysis and auto-fixing:** upload a requirements document (PDF, DOCX, or TXT) and have it parsed and analyzed by the AI.
- **ISTQB technique application:** choose which techniques to apply: Boundary Value Analysis, Equivalence Partitioning, State Transition, Decision Table, and Use Case Testing.
- **AI test case generation:** test cases are generated automatically for each requirement.
- **Traceability:** test cases stay linked to the requirements they came from.
- **Role-based expert review:** QA engineers and expert reviewers collaborate through review workflows.
- **Automated contract generation:** the AI automatically generates blockchain-ready smart contracts from approved test cases, with export options.
- **Secure access:** JWT authentication, role-based permissions, and a team directory.

## Screenshots

### Landing page
![Landing page](screenshots/01-landing.jpeg)

### Sign in
![Sign in](screenshots/02-login.jpeg)

### Upload requirements and choose ISTQB techniques
![Upload requirements](screenshots/03-upload-requirements.jpeg)

### Submitted requirements with detected ISTQB techniques
![Requirements](screenshots/04-requirements.png)

### AI-generated test cases in the expert review panel
![Expert review](screenshots/05-expert-review-test-cases.png)

### About
![About](screenshots/06-about.jpeg)

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS, Redux Toolkit |
| Backend | Python, Flask |
| AI | Google Gemini API, prompt engineering |
| Security | JWT, bcrypt, AES encryption |
| Testing | pytest |

## About the Source Code

This repository is a project showcase. The full source code is not published here and is available on request.
