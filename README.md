# Enterprise-Grade-DevOps-Professional-Course

# Detailed Description: Differentiate between Continuous Integration, Continuous Delivery, and Continuous Deployment.

### 1. Continuous Integration (CI)
- Developers frequently merge their code changes into a central repository.
- Automated builds and tests run immediately to catch bugs early.
- **Outcome:** Fast feedback loop for developers; ensures the codebase is always healthy.

### 2. Continuous Delivery (CD)
- Code changes are automatically built, tested, and prepared for a release to production.
- The deployment to the production environment requires a **Manual Approval** (e.g., clicking a button).
- **Outcome:** The code is always in a deployable state, but humans decide when to release.

### 3. Continuous Deployment (CD)
- Every change that passes all stages of your production pipeline is released to your customers automatically.
- There is **No Manual Intervention** or approval needed.
- **Outcome:** Faster delivery of features and fixes to production.


# Concept Task: Manual vs. Automated approval steps in Continuous Delivery vs. Continuous Deployment

The core difference between Continuous Delivery and Continuous Deployment lies in the final step of the release pipeline: the presence or absence of a human gatekeeper.

## Key Comparison

| Feature | Continuous Delivery | Continuous Deployment |
| :--- | :--- | :--- |
| **Production Gate** | Manual approval | Fully automated |
| **Process** | Code is always ready to deploy, but the pipeline stops right before the live environment. | The manual gate is completely removed from the pipeline. |
| **Action Required** | A human (Product Owner, QA Lead, or Release Manager) must explicitly click "Approve" or trigger a script. | Once code passes all automated tests and staging checks, it is instantly pushed without human intervention. |
| **Deployment Execution** | Scheduled or triggered manually based on business requirements. | Executed immediately and automatically by the CI/CD pipeline. |


# Hands-On Task: Theoretical CI/CD Pipeline Architecture

This section maps out the end-to-end CI/CD and DevOps lifecycle for a simple web application, detailing the objective and tool stack utilized at each operational stage.

## Pipeline Lifecycle Stages

| Stage | Objective | Tool Stack |
| :--- | :--- | :--- |
| **1. Plan** | Identify requirements and divide development tasks into manageable sprints. | Jira, Azure Boards |
| **2. Develop** | Write source code and manage changes using version control. | Git, GitHub, GitLab |
| **3. Build** | Automatically compile source code upon main branch merge and package it into a deployment artifact. | Jenkins, Maven, Gradle |
| **4. Test** | Execute automated tests to ensure application stability and functional quality. | JUnit, Selenium |
| **5. Release** | Prepare and lock down the verified application artifact, making it ready for deployment. | Jenkins (Release Management) |
| **6. Deploy** | Automate the shipping of the released artifact into staging or production environments. | Docker, Kubernetes, Jenkins |
| **7. Operate** | Manage application scaling, infrastructure configuration, and server uptime. | Kubernetes, Linux infrastructure |
| **8. Monitor** | Track system performance, user traffic, and application errors in real time. | Prometheus, Grafana, Splunk |

