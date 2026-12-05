// Load the separately configured Jenkins Shared Library; its global name must be kubeclan-ci.
@Library('kubeclan-jenkins-shared-library@main') _

// Use Declarative Pipeline for structured stages, conditions, timeouts, and post actions.
pipeline {
    // Run on a dedicated agent with Python, Poetry, Docker, AWS CLI, Gitleaks, Trivy, SonarScanner, and Argo CD CLI.
    agent any

    // Define safe execution controls for the whole build.
    options {
        // Prevent concurrent builds of this job from racing while publishing or deploying.
        disableConcurrentBuilds()
        // Stop the build if it exceeds one hour.
        timeout(time: 60, unit: 'MINUTES')
        // Add timestamps to console log lines.
        timestamps()
        // Retain only the latest 30 builds and 10 archived artifact sets.
        buildDiscarder(logRotator(numToKeepStr: '30', artifactNumToKeepStr: '10'))
        // Stop sibling parallel branches as soon as one branch fails.
        parallelsAlwaysFailFast()
        // Let our Shared Library perform checkout explicitly.
        skipDefaultCheckout(true)
    }

    // Define operator-supplied build inputs; these values are available through params.NAME.
    parameters {
        // Repository URL is supplied by the job user; replace the example organization/repo.
        string(name: 'GIT_REPOSITORY', defaultValue: 'https://github.com/ORG/attendance-api.git', description: 'Attendance API Git URL')
        // Branch name to fetch; for a Multibranch job, env.BRANCH_NAME can be used instead.
        string(name: 'GIT_BRANCH', defaultValue: 'main', description: 'Branch to build')
        // Select the environment to deploy to, if deployment is enabled.
        choice(name: 'DEPLOY_ENV', choices: ['dev', 'staging', 'production'], description: 'Deployment environment')
        // Keep deployment disabled by default; CI validation can run without publishing/deploying.
        booleanParam(name: 'DEPLOY_ENABLED', defaultValue: false, description: 'Push image and deploy after all gates pass')
        // Require an explicit approval before production deployment.
        booleanParam(name: 'REQUIRE_PROD_APPROVAL', defaultValue: true, description: 'Require production approval')
    }

    // Non-secret configuration; store all secret material in Jenkins Credentials or cloud identity.
    environment {
        // AWS region containing the target ECR repository.
        AWS_REGION = 'ap-southeast-2'
        // Replace with the 12-digit AWS account ID that owns the ECR registry.
        AWS_ACCOUNT_ID = '135110953020'
        // ECR repository name; create this repository before enabling image publishing.
        ECR_REPOSITORY = 'attendance-api'
        // Must exactly match the SonarQube installation name configured in Jenkins.
        SONARQUBE_SERVER = 'sonarqube-server'
        // Stable SonarQube project key for this service.
        SONAR_PROJECT_KEY = 'kubeclan-attendance-api'
        // Keep aligned with the Python version declared/supported by the Attendance API.
        PYTHON_VERSION = '3.12'
        // Keep Poetry's virtual environment inside the workspace for predictable tool discovery.
        POETRY_VIRTUALENVS_IN_PROJECT = 'true'
        // Disable interactive Poetry prompts in CI.
        POETRY_NO_INTERACTION = '1'
        // Base Argo CD app name; environment suffix is added during deployment.
        ARGOCD_APP = 'attendance-api'
        // Replace with the actual Argo CD API endpoint.
        ARGOCD_SERVER_URL = 'https://argocd.example.internal'
        // Jenkins built-in BUILD_NUMBER supplies a unique per-job tag.
        IMAGE_TAG = "${BUILD_NUMBER}"
        // Compose the full immutable image reference from account, region, repository, and tag.
        IMAGE_URI = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}:${IMAGE_TAG}"
    }

    stages {
        // Checkout source code and record its immutable Git revision.
        stage('Checkout') {
            steps {
                // Shared Library checkoutApp uses the Git plugin and Jenkins credential ID.
                checkoutApp(repositoryUrl: params.GIT_REPOSITORY, branch: params.GIT_BRANCH, credentialsId: 'github-readonly')
                // Capture commit metadata for traceability and OCI image labels.
                script {
                    // git rev-parse reads the exact checked-out commit from the local repository.
                    env.GIT_COMMIT_SHA = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
                    // Derive a short SHA for concise logs and notifications.
                    env.GIT_COMMIT_SHORT = env.GIT_COMMIT_SHA.take(12)
                    // Log only non-secret provenance information.
                    echo "Checked out ${env.GIT_COMMIT_SHORT} from ${params.GIT_BRANCH}"
                }
            }
        }

        // Fail early if expected source-control metadata or Poetry files are missing.
        stage('Validate Source') {
            steps {
                // Shared Library checks Git metadata and required files in the workspace.
                validateSource(requiredFiles: ['pyproject.toml', 'poetry.lock'])
            }
        }

        // Detect accidentally committed credentials before dependency installation or build.
        stage('Secret Scan') {
            steps {
                // Gitleaks writes a JSON report; findings fail the stage by default.
                runGitleaks(reportFile: 'reports/gitleaks.json', failOnFindings: true)
            }
        }

        // Install exactly the dependency versions locked in poetry.lock.
        stage('Install Dependencies') {
            steps {
                // Shared Library verifies the Python/Poetry toolchain and runs poetry install --sync.
                installPythonDependencies(pythonVersion: env.PYTHON_VERSION)
            }
        }

        // Lint and tests can run concurrently because both use the same checkout and installed dependencies.
        stage('Lint and Unit Tests') {
            parallel {
                // Ruff checks Python lint rules and formatting without modifying source.
                stage('Ruff') {
                    steps {
                        // The Ruff version should be pinned in the project's Poetry dev dependencies.
                        runRuff()
                    }
                }
                // Pytest creates JUnit and coverage reports for Jenkins and SonarQube.
                stage('Pytest') {
                    steps {
                        // Test and coverage paths are passed as explicit function arguments.
                        runPytest(junitFile: 'reports/junit.xml', coverageXml: 'reports/coverage.xml')
                    }
                }
            }
        }

        // Submit source and coverage information to SonarQube.
        stage('SonarQube Analysis') {
            steps {
                // The SonarQube installation injects server URL and its configured token.
                runSonarAnalysis(serverName: env.SONARQUBE_SERVER, projectKey: env.SONAR_PROJECT_KEY, coverageFile: 'reports/coverage.xml')
            }
        }

        // Wait for the asynchronous SonarQube result; a failed gate blocks later stages.
        stage('SonarQube Quality Gate') {
            steps {
                // Requires SonarQube webhook configured to Jenkins at /sonarqube-webhook/.
                waitForSonarQualityGate(timeoutMinutes: 10)
            }
        }

        // Scan dependencies and license policy in parallel after the lock file is available.
        stage('Dependency and License Checks') {
            parallel {
                // Trivy checks known vulnerabilities in supported dependency files.
                stage('Trivy Filesystem Scan') {
                    steps {
                        // HIGH and CRITICAL findings fail this policy gate.
                        runDependencyScan(reportFile: 'reports/dependency-scan.json', severity: 'HIGH,CRITICAL')
                    }
                }
                // License inventory is compared against the repository allowlist.
                stage('License Policy') {
                    steps {
                        // The allowlist must be reviewed and approved by the organization's legal/security owners.
                        checkDependencyLicenses(allowlistFile: 'ci/approved-licenses.txt', reportFile: 'reports/licenses.txt')
                    }
                }
            }
        }

        // Build a container image only after source, test, quality, and dependency gates pass.
        stage('Docker Build') {
            steps {
                // The helper adds source revision labels and applies the unique IMAGE_URI tag.
                buildDockerImage(imageUri: env.IMAGE_URI, commitSha: env.GIT_COMMIT_SHA)
            }
        }

        // Scan the local image before it is allowed to leave the build agent.
        stage('Container Image Scan') {
            steps {
                // Trivy blocks the push when configured severities are detected.
                scanDockerImage(imageUri: env.IMAGE_URI, reportFile: 'reports/trivy-image.json', severity: 'HIGH,CRITICAL')
            }
        }

        // Publish only when the operator explicitly enables deployment/publishing.
        stage('Push to Amazon ECR') {
            when {
                // A false parameter skips this stage; it does not count as a successful push.
                expression { return params.DEPLOY_ENABLED }
            }
            steps {
                // The Jenkins agent should use an attached IAM role, not long-lived AWS keys.
                pushImageToEcr(imageUri: env.IMAGE_URI, region: env.AWS_REGION, repository: env.ECR_REPOSITORY)
            }
        }

        // Add a human approval checkpoint before a production deployment.
        stage('Production Approval') {
            when {
                // Only production deployments with the approval switch enabled need this checkpoint.
                expression { return params.DEPLOY_ENABLED && params.DEPLOY_ENV == 'production' && params.REQUIRE_PROD_APPROVAL }
            }
            steps {
                // Limit how long a pending approval can hold an executor/build open.
                timeout(time: 15, unit: 'MINUTES') {
                    // Configure authorized submitters in Jenkins or replace this with an approval plugin.
                    input message: 'Approve Attendance API deployment to PRODUCTION?', ok: 'Approve'
                }
            }
        }

        // Ask Argo CD to sync the desired GitOps state for the selected environment.
        stage('Deploy with Argo CD') {
            when {
                // Deployment is opt-in; ordinary CI runs do not change a running environment.
                expression { return params.DEPLOY_ENABLED }
            }
            steps {
                // Argo CD app must be configured to accept image.repository and image.tag Helm parameters.
                deployWithArgoCD(serverUrl: env.ARGOCD_SERVER_URL, appName: "${env.ARGOCD_APP}-${params.DEPLOY_ENV}", imageUri: env.IMAGE_URI, credentialsId: 'argocd-token')
            }
        }

        // Check the externally reachable health endpoint after Argo CD reports the app healthy.
        stage('Post-Deployment Health Check') {
            when {
                // Do not call environment endpoints on CI-only runs.
                expression { return params.DEPLOY_ENABLED }
            }
            steps {
                // Replace this example DNS convention/path with the real health URL per environment.
                verifyHttpHealth(healthUrl: "https://${params.DEPLOY_ENV}.attendance.example.com/health", retries: 12, delaySeconds: 10)
            }
        }
    }

    // Post conditions run after the stages and are used for reports, cleanup, and notifications.
    post {
        // Archive diagnostic reports regardless of success/failure; do not mask the original result if none exist.
        always {
            archiveArtifacts artifacts: 'reports/**/*', allowEmptyArchive: true, fingerprint: true
            // Remove workspace contents to reduce cross-build contamination on reusable agents.
            cleanWs()
        }
        // Send a Slack success notification with build/image provenance.
        success {
            sendSlackNotification(channel: '#ci-notifications', status: 'SUCCESS', imageUri: env.IMAGE_URI)
        }
        // Send a Slack failure notification with a link to the Jenkins build.
        failure {
            sendSlackNotification(channel: '#ci-notifications', status: 'FAILURE', imageUri: env.IMAGE_URI)
        }
        // Report an aborted or timed-out build distinctly from a failure.
        aborted {
            sendSlackNotification(channel: '#ci-notifications', status: 'ABORTED', imageUri: env.IMAGE_URI)
        }
    }
}
