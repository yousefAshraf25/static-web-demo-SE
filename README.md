# SCU University – Software Architecture Engineering course

## Project Overview

This project is a static website for SCU University, created as part of a Software Architecture Engineering Project.

The project demonstrates the implementation of a **CI/CD (Continuous Integration and Continuous Deployment) pipeline using GitHub Actions**.

The website includes information about SCU University, Software Engineering, CI/CD Pipeline concepts, and the Software Architecture Engineering course.

 Technologies Used

- HTML5
- CSS3
- JavaScript
- Node.js
- Git and GitHub
- GitHub Actions
- GitHub Pages

## Project Structure

```
static-web-demo-SE/
│
├── .github/
│   └── workflows/
│       └── main.yml
│
├── src/
│   ├── index.html
│   └── style.css
│
├── tests/
│   └── site.test.js
│
├── package.json
└── README.md
```

## CI/CD Pipeline

The project uses GitHub Actions to automate testing, building, and deployment.

The workflow is defined in:

`.github/workflows/main.yml`

The pipeline consists of three separate jobs:

### 1. Test Job

- Checks out the repository.
- Sets up Node.js.
- Runs automated tests using `npm test`.
- Verifies that the required website files and navigation tabs exist.

### 2. Build Job

- Runs after the Test job succeeds.
- Creates a production directory named `dist`.
- Copies the website files from `src` into `dist`.
- Checks that `index.html` exists.
- Uploads the production files as a GitHub Actions artifact named `website-build`.

### 3. Deploy Job

- Runs after the Build job succeeds.
- Downloads the `website-build` artifact.
- Configures GitHub Pages.
- Uploads the deployment artifact.
- Deploys the website using GitHub Pages.

## Automatic Workflow Trigger

The pipeline runs automatically whenever changes are pushed to the `main` branch.

It can also be started manually using the `workflow_dispatch` event.

This ensures that website changes are automatically tested, built, and deployed.

## Running the Tests Locally

Make sure Node.js is installed.

Run the following command in the project directory:

```bash
npm test
```

The automated test script is located at:

`tests/site.test.js`

## Live Website

Visit the deployed website:

https://yousefAshraf25.github.io/static-web-demo-SE/

## GitHub Repository

https://github.com/yousefAshraf25/static-web-demo-SE

## Workflow Results

The successful GitHub Actions workflow demonstrates:

- Automated testing.
- Successful website building.
- Artifact upload and download between jobs.
- Automated deployment to GitHub Pages.
- Automatic execution after code changes are pushed to `main`.

## Conclusion

This project demonstrates how GitHub Actions can automate the software delivery process through separate Test, Build, and Deploy jobs.

It provides an example of a simple CI/CD pipeline that improves development efficiency and enables automatic website deployment.
