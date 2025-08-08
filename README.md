# oddball-code-challenge-repo-1754685516777

# DevOps Infrastructure Automation Challenge

## Problem Description
Your task is to create a simple CI/CD pipeline using Github Actions and deploy a simple web application into a Kubernetes cluster. The application can be as simple as a "Hello, World!" written in the language of your choice. The pipeline should include stages for building the application, running tests (if applicable), building a Docker container for the application, and deploying the container to the Kubernetes cluster.

## Requirements
- The pipeline should be defined in a .github/workflows/main.yml file in the root of your repository.
- The application should be packaged into a Docker container as part of the CI/CD pipeline.
- The application should be deployed into a Kubernetes cluster as part of the CI/CD pipeline.
- The Kubernetes cluster can be a local Minikube cluster, a cloud-based Kubernetes service, or any other Kubernetes environment you have access to.

## Technical Specifications
- Use Github Actions for the CI/CD pipeline.
- Use Docker for creating a container for your application.
- Use Kubernetes for deploying your application.

## Evaluation Criteria
- Correctness: Does the pipeline work as expected? Does the application get built, packaged, and deployed successfully?
- Completeness: Did you include all stages (build, test, package, deploy) in your pipeline?
- Clarity: Is your code and configuration easy to read and understand? Did you include comments explaining your decision-making process and any challenges you encountered?
- Robustness: How well does your solution handle potential errors and edge cases?

## Submission Instructions
Please submit a link to the Github repository containing your solution. The repository should contain all the code and configuration files needed to run your pipeline, as well as a README.md file with instructions on how to run your pipeline and any other relevant information about your solution.

Please ensure your Github Actions pipeline is triggered on push so we can see the results of the pipeline runs in your repository's Actions tab. 

If your solution requires any specific environment or setup, please include detailed instructions in your README.md file.