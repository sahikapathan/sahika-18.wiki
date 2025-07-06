**🔁CI (Continuous Integration)**
A development practice where developers frequently merge code changes into a shared
repository. Each merge triggers automated builds and tests to detect issues early.


🚀**CD (Continuous Deployment / Continuous Delivery)**


🔄**Pipeline**
A set of automated steps to build, test, and deploy code. It defines the flow from code
commit to production deployment, often consisting of multiple stages (build → test →
deploy).


🐳**Docker Hub**
A cloud-based registry service by Docker where users can find, share, store, and manage
Docker container images.


🔒**Private Registries**
Docker image repositories that are not public. Organizations use them to securely store
and distribute proprietary images (e.g., Amazon ECR, GitHub Container Registry, Harbor).

**📥Pushing and Pulling Images**
>Push : upload a local docker image to a remote registry.
>Pull : download a docker image from a registry to your local machine. 

**🏗Multi-Stage Builds**
A Docker file technique where multiple FROM instructions are used to create cleaner,
smaller images by separating build and runtime environments. Great for optimizing image
size and security.

**GitHub Actions Basics**
Workflows: YAML files that define automated processes (CI/CD).
Jobs: A group of steps that run in the same environment.
Steps: Individual tasks like checking out code, installing dependencies, or running
tests.
Triggers: Events that initiate workflows, like push , pull_request , or schedule .

**Docker Deployment Methods**
Local Deployment: Running Docker containers on your development machine or onprem servers.
Cloud Deployment: Deploying containers on cloud platforms (AWS, Azure, GCP)
using services like ECS, AKS, GKE, or AppRunner.

**Blue-Green Deployement**
Releases new updates to a small subset of users before rolling it out to everyone. It’s a
way to test in production without impacting all users.


🔁**Rolling Deployment**
Updates instances in batches without downtime. Gradually replaces old versions with
new ones, reducing risk while keeping the system available.


☁️**Cloud Provisioning Basics**
EC2 (Elastic Compute Cloud): A virtual server in AWS used to run applications.
Firewall Rules: Security rules that control inbound/outbound traffic to instances.
Ports: Communication endpoints (e.g., port 80 for HTTP, 443 for HTTPS, 22 for SSH)
that must be open for specific services to work.


