LearningSteps - origin
A secure, production-ready deployment of the LearningSteps API and PostgreSQL database on Microsoft Azure.
About the Project
Transitioning a local application to a secure cloud environment is a major challenge. This project demonstrates how to take the LearningSteps API off localhost and deploy it in a two-tier architecture on Microsoft Azure, separating public and private resources for maximum security.
Architecture Overview
 * Public Tier: Houses the FastAPI server, handling incoming traffic and acting as the gateway.
 * Private Tier: Hosts the PostgreSQL database, completely isolated from the internet, accepting connections only from the public tier.
Security & Networking
 * Network Security Groups (NSGs): Configured to strictly filter traffic between tiers and restrict external access.
 * Subnets: Dedicated subnets for the web application and the database layer.
Getting Started
To run and test this project locally:
 * Clone the repository: git clone <your-repo-url>
 * Set up the environment variables and dependencies (refer to the repo's documentation).
 * Start the FastAPI server and connect to the database instance.
Deployment Highlights
Key services and infrastructure used on Microsoft Azure:
 * Azure Virtual Network (VNet)
 * Network Security Groups
 * Subnet segmentation
Contributing
Contributions are welcome! Please fork the repository, create a feature branch, and submit a pull request. Feedback, testing, and bug reports help make the project better.
