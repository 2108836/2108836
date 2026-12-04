## Hi, I'm Talha Shahid 👋

Cloud and DevOps engineer based in the UK. I graduated with a **BSc (Hons) Information Technology, First Class** from the University of Hertfordshire (2026). During my placement year I worked as a Junior IT Support Engineer.

I like building cloud systems that are automated, secure and reliable. I'm now turning that interest into research on **how deployment strategies affect reliability, downtime and cost in the cloud**.

### Featured project

**[AWS DevOps Production Deployment](https://github.com/2108836/aws-devops-production-project)**
A containerised Python app deployed on AWS, with all infrastructure written in Terraform:

- Private EC2 instances in an Auto Scaling Group behind an Application Load Balancer
- GitHub Actions CI/CD that signs in to AWS with OIDC (no stored access keys)
- Images tagged by Git commit and stored in Amazon ECR. The version to run is kept in SSM Parameter Store
- Immutable deployments through Auto Scaling Instance Refresh. The pipeline only succeeds once the new instances pass health checks
- CloudWatch monitoring, plus written [architecture](https://github.com/2108836/aws-devops-production-project/blob/main/docs/architecture.md) and [design decision](https://github.com/2108836/aws-devops-production-project/blob/main/docs/decisions.md) records

### Learning path: CI/CD in four stages

| Repo | Stage |
|---|---|
| [CI-CD-02](https://github.com/2108836/CI-CD-02) | Unit tests and Docker build in a GitHub Actions CI pipeline |
| [CI-CD-03](https://github.com/2108836/CI-CD-03) | Refined CI workflow |
| [CI-CD-04](https://github.com/2108836/CI-CD-04) | Deployment to AWS plus a manual rollback workflow |
| [CI-CD-05](https://github.com/2108836/CI-CD-05) | Flask app deployed and rolled back through AWS Systems Manager |

### Tools I use

`AWS` · `Terraform` · `Docker` · `GitHub Actions` · `Linux` · `Python` · `SQL`

### Currently

- 🔬 Studying immutable vs in-place deployment strategies on AWS: deployment time, rollback time, downtime and cost
- 🎓 Preparing for a research master's (MPhil) in cloud computing

### Contact

[LinkedIn](https://www.linkedin.com/in/talha-shahid-5b38a1264) · shahidt936@gmail.com
<!--
**2108836/2108836** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
