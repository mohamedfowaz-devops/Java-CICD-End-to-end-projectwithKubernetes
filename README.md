**Ultimate CI/CD Pipeline for Java Application using Jenkins, Maven, SonarQube, Docker, Kubernetes & Argo CD**

An end-to-end DevOps project that automates the build, testing, code quality analysis, containerization, and deployment of a Java Spring Boot application to Kubernetes using a CI/CD pipeline and GitOps principles.

The project demonstrates how source code changes can flow from a Git repository through Jenkins automation to a Kubernetes deployment managed by Argo CD.
<img width="1327" height="662" alt="image" src="https://github.com/user-attachments/assets/e4df9c5e-f2da-42cd-9c84-4324c51a7845" />


📌** Project Overview**

In traditional deployment processes, developers or operations engineers often need to build applications, run tests, create Docker images, update deployment configurations, and deploy applications manually. These steps can be time-consuming and prone to human error.

This project automates these activities using a CI/CD pipeline.

When new code is pushed to the source code repository, a webhook triggers Jenkins. Jenkins builds the application using Maven, performs code quality analysis using SonarQube, executes tests, builds a Docker image, and pushes the image to Docker Hub.

An image updater updates the image tag in the Kubernetes manifests repository. Argo CD detects the manifest change and synchronizes the desired state with the Kubernetes cluster.

**Key objectives**

Automate the Java application build and deployment process.

Integrate code quality checks and automated testing.

Package the application into a Docker container.

Maintain Kubernetes deployment configurations in Git.

Implement GitOps-based continuous delivery using Argo CD.

Reduce manual deployment effort and improve release consistency.

Demonstrate the complete DevOps workflow, from source code to a running application.

**Architecture components**

**Component   **                      ** Responsibility**



**Git source repository** - Stores application source code and triggers the pipeline through a webhook.

**Jenkins **- Orchestrates the CI/CD stages.

**Maven **- Compiles the Java source code, resolves dependencies, and packages the application.

**SonarQube** - Analyzes source code for quality issues and supports quality gate checks.

**Automated tests**- Validate application behavior before the image is released.

**Docker** - Packages the application and its runtime dependencies into a container image.

**Docker Hub** - Stores versioned Docker images.

**Image updater **- Updates the image tag in the Kubernetes manifests repository.
**
Manifests repository** - Stores Kubernetes deployment and service configuration files.

**Argo CD** - Monitors Git-based desired state and synchronizes Kubernetes resources.

**Kubernetes** - Runs and manages the containerized application.

**Request flow**

The user opens the application URL in a browser.

The request reaches the Kubernetes Service through the configured access path.

The Service routes traffic to an available application Pod.

The Spring Boot application processes the HTTP request.

The application handles the / endpoint and returns the index view.

The browser displays the rendered HTML page to the user.

The application uses Spring Boot, Spring MVC, and a view template to display a message confirming the Maven build and Kubernetes deployment.

⚙️** CI/CD Pipeline Workflow**

**1. Source code and webhook**

Application source code is maintained in Git. A repository webhook triggers Jenkins when a relevant change is pushed.

**2. Build using Maven**

Jenkins runs the Maven build to compile the application, resolve dependencies, execute configured tests, and generate the packaged artifact.
**3. Code quality analysis**

SonarQube analyzes the source code to identify code quality issues and potential bugs. The pipeline can use the configured quality gate to decide whether the release should proceed.
**
4. Automated testing**

Automated tests validate the application before containerization. Failed builds, tests, or quality checks should prevent the image from progressing to the next release stage.

**5. Docker image creation**

The application is packaged into a Docker image using a Dockerfile.

docker build -t <dockerhub-username>/java-cicd:<tag> .

**6. Push the image**

The generated image is pushed to Docker Hub so that Kubernetes can retrieve the selected version.

docker push <dockerhub-username>/java-cicd:<tag>

Use the actual image name and tag configured in the Jenkins pipeline.

**7. Update Kubernetes manifests**

The image updater modifies the image tag in the Kubernetes manifests repository. This records which application version should be deployed.

**8. GitOps deployment with Argo CD**

Argo CD monitors the manifests repository and detects configuration changes. It synchronizes the desired configuration with the Kubernetes cluster.

**9. Application validation**

After synchronization, the application Pods should become ready and the Service should route requests to the application. Deployment validation confirms that the intended version is running.

**Expected benefits**

**Reduced deployment time: **Automation removes repetitive manual build and deployment steps.

**Fewer human errors: **Standardized pipeline stages reduce mistakes in commands, image tags, and deployment configuration.

**Faster feedback:** Build failures, test failures, and code quality issues can be detected earlier.

**Consistent releases:** The same configured process can be used for successive application versions.

**Improved traceability: **Source changes, image versions, and manifest updates can be tracked through Git.

**GitOps-based deployment: **Git becomes the source of truth for the desired Kubernetes application configuration.

**Easier maintenance: **Versioned configuration and automated workflows make the deployment process easier to understand and repeat.

Example command:

mvn clean package

3. Code quality analysis

SonarQube analyzes the source code to identify code quality issues and potential bugs. The pipeline can use the configured quality gate to decide whether the release should proceed.

4. Automated testing

Automated tests validate the application before containerization. Failed builds, tests, or quality checks should prevent the image from progressing to the next release stage.

5. Docker image creation

The application is packaged into a Docker image using a Dockerfile.

docker build -t <dockerhub-username>/java-cicd:<tag> .

6. Push the image

The generated image is pushed to Docker Hub so that Kubernetes can retrieve the selected version.

docker push <dockerhub-username>/java-cicd:<tag>

Use the actual image name and tag configured in the Jenkins pipeline.

7. Update Kubernetes manifests

The image updater modifies the image tag in the Kubernetes manifests repository. This records which application version should be deployed.

8. GitOps deployment with Argo CD

Argo CD monitors the manifests repository and detects configuration changes. It synchronizes the desired configuration with the Kubernetes cluster.

9. Application validation

After synchronization, the application Pods should become ready and the Service should route requests to the application. Deployment validation confirms that the intended version is running.
