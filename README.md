Today's main challenge based on your instructions and issues revolves around correctly building and deploying Docker images on AWS EC2 instances within a fully automated infrastructure stack.vscvz

Docker Build Context Management: Ensuring all needed files like Dockerfile, requirements.txt, and app source code are properly placed and accessible where docker build runs. Missing or misplaced files cause build failures.

Image Naming and Registry Access: Using correct and accessible Docker image names when building and running containers. If pulling from a private registry, Docker authentication setup (docker login) is essential.

Network and Security Group Configuration: Properly setting up AWS VPC subnets, route tables, and security groups to allow just the necessary traffic flows (e.g., SSH from your IP, HTTP between machines) without opening security holes.

Automation and Idempotency: Writing robust IaC scripts (Terraform, bash, Python) that can run multiple times safely and handle errors or failures gracefully, while orchestrating VM provisioning, Docker deployments, firewall rules, and health checks.

Validation and Monitoring: Automating tests with SSH commands and Wireshark captures to verify connectivity, service availability, and correct traffic flow patterns under real-world conditions.

