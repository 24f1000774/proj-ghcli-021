# Project: LLM Code Deployment

**Author:** Shraddha Dubey ([24f1000774](https://github.com/24f1000774))

## Overview
This project demonstrates an automated workflow for building, deploying, and updating a web application using LLM-assisted code generation. The app is deployed to GitHub Pages and supports evaluation via a custom API endpoint.

## Features
- Receives POST requests with an app brief
- Uses an LLM to automatically generate the app code
- Pushes code to a public GitHub repository
- Deploys the live site on GitHub Pages
- Supports POST requests for further feature updates and redeployment

## Live Demo
Visit the deployed app here:  
[https://24f1000774.github.io/proj-ghcli-021/](https://24f1000774.github.io/proj-ghcli-021/)

## Setup & Usage
1. **Clone the repo:**
git clone https://github.com/24f1000774/proj-ghcli-021.git


2. **Install dependencies:**
npm install

3. **Start the API server:**
node index.js

4. **Test API endpoint:**
Send POST requests with JSON as described in the project.

Example API Request
Send a test POST request:
Invoke-WebRequest -Uri "http://localhost:3000/api-endpoint" -Method POST -Body '{"email":"24f1000774@ds.study.iitm.ac.in","secret":"MY_SECRET_VALUE","task":"proj-ghcli-021","round":1,"brief":"Create a minimal site with welcome message","checks":["MIT license", "README"],"evaluation_url":"https://httpbin.org/status/200","attachments":[]}' -ContentType "application/json"

## Project Structure
- `index.html` — The main web page
- `script.js` — JavaScript logic for the app
- `LICENSE` — MIT License
- `README.md` — Documentation (this file)

## License
This project is licensed under the [MIT License](LICENSE).


