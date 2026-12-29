# Real-Time DevOps & SRE Interview Questions

> Interview questions and scenarios, formatted for GitHub. Original question wording, order, repeated entries, and technical details are retained.

## Table of Contents

1. [ROUND 1](#section-1)
2. [ROUND 2](#section-2)
3. [ROUND 3 - Senior-Level Scenarios](#section-3)
4. [Accenture – DevOps-SRE Engineer Questions](#section-4)
5. [HCLTech – AWS Platform Engineer Questions](#section-5)
6. [LTIMindtree – Azure DevOps Engineer](#section-6)
7. [Capgemini – DevOps Engineer](#section-7)
8. [Deloitte – DevOps Engineer](#section-8)
9. [Wipro | Senior DevOps Engineer](#section-9)
10. [Infosys | DevOps Engineer](#section-10)
11. [Deloitte | DevOps Engineer](#section-11)
12. [DevOps - Latest Interview Questions (2026 Trend)](#section-12)
13. [HCLTech DevOps](#section-13)
14. [DevOps Questions — Day 1/30](#section-14)
15. [PwC - Senior DevOps Engineer](#section-15)
16. [Atlassian - Platform / DevOps Engineer](#section-16)
17. [PTC Experience](#section-17)
18. [Infosys – DevOps Engineer](#section-18)
19. [Oxcytech – DevOps Engineer](#section-19)
20. [General Questions](#section-20)
21. [Kubernetes Real-world scenarios that separate good engineers from great ones:](#section-21)
22. [Qualcomm – AWS DevOps Engineer](#section-22)

**Original reference:** [RealTime Questions](https://github.com/muralibcamba-ops/DevOps/blob/main/RealTime_Questions.md#infosys--devops-engineer-1)

---

<a id="section-1"></a>
## ROUND 1

1. Linux load is high, but CPU usage is low. Why?
2. Pipeline succeeds, but production serves the old build. Debug it.
3. How do you troubleshoot intermittent DNS and network failures?
4. Design a secure CI/CD pipeline with automated rollback.
5. How do you eliminate configuration drift across environments?

<a id="section-2"></a>
## ROUND 2

1. How do you recover Terraform state after a failed apply?
2. How do you handle manual production changes without losing Terraform state?
3. Kubernetes Pods are healthy, but p99 latency spikes. Why?
4. How do you debug recurring Kubernetes node failures?
5. Design multi-AZ AWS infrastructure with disaster recovery.
6. AWS costs rise 40% without traffic growth. Find the cause.

<a id="section-3"></a>
## ROUND 3 - Senior-Level Scenarios

1. Production is down with thousands of alerts. What do you do first?
2. How do you reduce deployment failures without slowing releases?
3. Plan a zero-downtime database migration with rollback.
4. A critical vulnerability is found in a running container. What next?
5. How do you prevent cascading failures from a failing downstream API?
6. How do you stop recurring incidents through SRE practices?

<a id="section-4"></a>
## Accenture – DevOps-SRE Engineer Questions

1. Tell me about yourself and your DevOps experience.
2. Explain the CI/CD pipeline used in your current project.
3. How would you build a CI/CD pipeline from scratch? Which tools would you choose?
4. Given a list of Kubernetes Pods, how would you identify the problematic Pods and troubleshoot them?
5. How would you schedule a script to execute every two hours?
6. How do you troubleshoot a Kubernetes Pod in CrashLoopBackOff?
7. Why do we use monitoring tools such as Prometheus and Zabbix?
8. Why would you choose Terraform over AWS CloudFormation?
9. Explain your current project and responsibilities.
10. How do you manage secrets using HashiCorp Vault, and why would you use it?
11. Explain Kubernetes architecture.
12. You maintain separate CI and CD pipelines in Jenkins. How do you configure them, and what triggers are used?
13. How do you manage Terraform State Locking and infrastructure drift?
14. How would you create a multi-stage Dockerfile for a Maven application?
15. Write a multi-stage Dockerfile and explain its stages.
16. What is the purpose of a multi-stage Docker build?
17. How have you integrated Prometheus with Grafana?
18. How do you configure alerts in Prometheus and Grafana?
19. Have you worked with GitHub or GitLab?
20. How would you undo a bad Git commit that has already been pushed to the main branch?

<a id="section-5"></a>
## HCLTech – AWS Platform Engineer Questions

1. Explain Jenkins architecture.
2. What is the difference between Jenkins Controller and Agents?
3. What are the steps involved in CI/CD automation?
4. What are Jenkins Shared Libraries?
5. How do you identify and troubleshoot Jenkins pipeline failures?
6. How do you integrate Jenkins with AWS?
7. What are Terraform Modules, and how is a Terraform project structured?
8. What is the Terraform state file, and where is it stored?
9. What is the difference between Terraform resource blocks and data blocks?
10. What is Terraform State Locking, and why do we use it?
11. What is a Terraform Module?
12. What is the difference between Docker COPY and ADD?
13. What is the difference between Docker RUN and CMD?
14. What happens if you do not specify EXPOSE in a Dockerfile? Will the application still work?
15. What is AWS Landing Zone and AWS Control Tower?
16. Have you implemented AWS Landing Zone and Control Tower, or have you only worked with them theoretically?
17. What is Account Factory in AWS Control Tower?
18. What is a Service Control Policy (SCP)? Explain a practical use case.
19. At which level can you apply an SCP: Organizational Unit or AWS account?
20. What is the difference between an SCP and an IAM policy?

<a id="section-6"></a>
## LTIMindtree – Azure DevOps Engineer

1. Tell me about yourself and your DevOps experience.
2. Explain your current project architecture.
3. Why do you use AWS EKS instead of ECS?
4. Have you handled cloud cost or budget management?
5. How do you configure monitoring tools such as CloudWatch and Grafana?
6. Write a Bash script to check disk usage and CPU usage.
7. Write a Terraform configuration to create an EC2 instance.
8. What would you do if the Terraform state file became corrupted?
9. How do you manage infrastructure that was created manually outside Terraform?
10. What steps do you take to prevent accidental infrastructure deletion?
11. What would you do if a Jenkins pipeline failed?
12. What is the difference between CMD and RUN in Docker?
13. How do you configure automatic Jenkins triggers when code is pushed to GitHub?
14. Explain the deployment strategies you have used in your projects.
15. What actions do you take when handling a P1 production incident?
16. How do you prevent multiple team members from running Terraform operations simultaneously?
17. How would you design a disaster recovery process for zero-downtime applications?
18. What is your experience with Windows in-place upgrades?
19. Are you comfortable working rotational shifts and supporting maintenance activities?
20. Explain your current project and the responsibilities you handle.

<a id="section-7"></a>
## Capgemini – DevOps Engineer

1. How do you combine multiple Git commits into a single commit?
2. What is a Fast-Forward Merge in Git?
3. Where is the Terraform state file stored?
4. What is Terraform State Locking, and why is it important?
5. What are Terraform Modules?
6. Why do we store Terraform state in an S3 bucket instead of Git?
7. Which Jenkins file contains all the pipeline stages?
8. Explain the different stages in a Jenkins CI/CD pipeline.
9. How do you troubleshoot a Kubernetes Pod in CrashLoopBackOff?
10. What is a VPC Endpoint in AWS?
11. What is the difference between Gateway and Interface VPC Endpoints?
12. How do you send traffic privately to AWS services without using the internet?
13. What are the different types of S3 Replication?
14. What is S3 Cross-Region Replication?
15. How would you restrict force pushes to the master branch when developers use feature branches?
16. What is Git Cherry-Pick?
17. Which build tools do you commonly use with Jenkins?
18. What does the git checkout command do?
19. Write a basic example of a CI/CD pipeline.
20. What happens when you execute the Docker build command?

<a id="section-8"></a>
## Deloitte – DevOps Engineer

1. Explain the CI/CD workflow you follow in your current project. How do you define and invoke pipelines in Jenkins?
2. What are Jenkins Shared Libraries, and how do you write and define them?
3. What types of applications do you deploy using Jenkins pipelines, and which deployment tools do you use?
4. Your Jenkins pipeline runs, but the build does not start. What could be causing this?
5. What is a webhook, and how is it used in a CI/CD pipeline?
6. How do you create and manage Kubernetes clusters using Terraform?
7. What is the difference between Kubernetes control-plane and worker nodes?
8. What common Kubernetes errors have you encountered, such as CrashLoopBackOff and ImagePullError? How did you resolve them?
9. Which kubectl command would you use to access a running Pod?
10. Explain the basic folder structure of a Helm chart. Which commands do you use to deploy it?
11. What are the stages involved in building a Docker image?
12. What is the difference between ENTRYPOINT and CMD in Docker?
13. How do you manage connectivity between databases, EC2, EKS and ECS?
14. Which container registry do you use to store Docker images?
15. How do you troubleshoot a service that becomes slow under heavy load?
16. Write a Bash script to identify the processes consuming the highest CPU and memory.
17. How do you build secure and minimal Docker images?
18. Explain Kubernetes Deployments, Services and rolling updates.
19. How do you implement zero-downtime deployments?
20. How would you add approval gates and an auditable release trail to a CI/CD pipeline?

<a id="section-9"></a>
## Wipro | Senior DevOps Engineer

1. Briefly explain your experience, current project, and responsibilities.
2. An application hosted on AWS EC2 behind a Load Balancer suddenly becomes unavailable. How would you troubleshoot it?
3. Your AWS bill has increased suddenly. How would you identify the reason?
4. A developer needs an EC2 instance for local deployment. What type of instance would you create?
5. A Kubernetes Pod is in CrashLoopBackOff. How would you troubleshoot it?
6. A Kubernetes Deployment is successful, but the application is not accessible externally. How would you investigate?
7. What happens when a Kubernetes worker node fails?
8. What production-level configurations should you consider when creating a Pod?
9. What is Git, and which branching strategy do you follow?
10. How would you write a YAML pipeline to test and deploy code from Dev to UAT?
11. What is Maven, and what are its repositories?
12. How would you deploy an application across 100 servers using Ansible?
13. Docker containers stop suddenly after starting. How would you troubleshoot them?
14. A Jenkins deployment pipeline works in Dev but fails in Production. How would you investigate?
15. What is Argo CD, and why is it used?
16. What is GitOps?
17. How do you configure subdomains in AWS?

<a id="section-10"></a>
## Infosys | DevOps Engineer

1. What are your day-to-day activities in your current project?
2. How do you reduce Docker image size?
3. What is HPA in Kubernetes, and how do you implement it?
4. What branching strategy do you follow?
5. What is Pod Affinity in Kubernetes?
6. What is your team size?
7. How many Pods do you manage in your Kubernetes environment?
8. Explain Kubernetes architecture.
9. What is a Security Group, and what is its default traffic rule?
10. Explain a task or tool that you implemented from scratch.
11. What difficulties have you faced while building Docker images?
12. Why do we use Terraform?
13. What Terraform modules have you used?
14. What Kubernetes-related tasks do you perform in your project?
15. What tools do you use in your current project?
16. Give a brief overview of your client project.
17. How do you set up a Prometheus dashboard?
18. How is monitoring data collected by Prometheus?
19. What alerts have you configured in Grafana?
20. Do you have experience with Python scripting?

<a id="section-11"></a>
## Deloitte | DevOps Engineer

1. What types of Jenkins pipelines have you worked with?
2. How do you trigger Jenkins automatically after a Git commit?
3. What credentials do you use in Jenkins pipelines, and how do you configure GitLab?
4. Write a Jenkins Groovy script.
5. Write a GitLab CI YAML file.
6. What is AWS Lambda?
7. A Lambda function fails within 1–2 seconds. What could be the reason?
8. How can Lambda A trigger Lambda B after completing its execution?
9. You created an EC2 instance but lost its PEM key. What would you do?
10. Explain Kubernetes architecture.
11. What does a Kubernetes Pod consist of?
12. What is the Kubernetes API Server?
13. What happens to a Kubernetes cluster if the API Server goes down?
14. What is a Dockerfile?
15. Write a Dockerfile for an application.
16. What does only: main mean in GitLab YAML?
17. What is a Pod in Kubernetes?
18. Write a Kubernetes YAML manifest.
19. Write a GitLab CI YAML pipeline.
20. What happens when you create a Pod without specifying a namespace?

<a id="section-12"></a>
## DevOps - Latest Interview Questions (2026 Trend)

Frequently asked questions for 3-5 years of DevOps experience.

### Linux & System Administration

- How do you troubleshoot high CPU or memory usage?
- Server is reachable but the application isn't. What do you check?
- How do you troubleshoot disk and network issues?

### CI/CD

- Pipeline succeeds but deployment fails. Why?
- How do you implement zero-downtime deployment?
- Blue-Green vs Canary deployment?
- How do you safely roll back a failed release?

### Docker & Kubernetes

- Container works locally but fails in production. Why?
- How do you troubleshoot CrashLoopBackOff?
- Pods are Running but users get 5xx errors. What do you check?
- How do you handle a NotReady Kubernetes node?

### Terraform & Cloud

- Terraform shows no drift but infrastructure was changed manually. What now?
- How do you manage Terraform state safely?
- EC2 is healthy but the application is unreachable. How do you troubleshoot?
- How do you design highly available infrastructure?

### Monitoring & Production

- CPU and memory are normal, but latency increased 10x. What do you check?
- Thousands of alerts fire at once. How do you find the real problem?
- Logs look normal but users are reporting failures. What next?
- How do you perform Root Cause Analysis?

### DevOps Architecture

- How would you design a highly available CI/CD platform?
- How would you handle disaster recovery?
- How would you design centralized monitoring and logging?

### The trend is changing.

DevOps interviews aren't only about:
**❌** “What is Kubernetes?”
**❌** “What is Docker?”

They're increasingly about:
“Production is broken. What would you do?”

Knowing the tools is expected.
Knowing how to troubleshoot with them is the real test.

1. How does Kubernetes decide which node to schedule a pod on?
2. What happens internally when you run kubectl apply?
3. How does Kubernetes service discovery work?
4. What is the difference between readiness and liveness probes internally?
5. How does Horizontal Pod Autoscaler (HPA) make scaling decisions?
6. What happens internally when you run docker run?
7. How does Docker layer caching work?
8. How does Terraform dependency graph (DAG) work internally?
9. How does Terraform handle state locking and consistency?
10. What happens internally in a CI/CD pipeline from commit → deploy?
11. How does a pipeline handle parallel jobs and dependencies?
12. How does AWS Load Balancer route traffic?
13. What happens internally when you hit a CloudFront URL?
14. How does DNS resolution work step by step?
15. How does Git merge and rebase differ internally?
16. How does Kubernetes handle pod failures and self-healing?
17. What happens during a rolling deployment in Kubernetes?
18. How do logs, metrics, and traces work together in observability?
19. What happens when your system goes down - how do you approach it?
20. What are the most common production mistakes in DevOps setups?

### LINUX & SYSTEMS

1. Server CPU is 30%, but the application is extremely slow. What do you check?
2. Disk usage reaches 95%. The application starts failing. How do you troubleshoot?
3. A process keeps getting killed unexpectedly. How do you find out why?
4. Memory usage keeps increasing over several days. How do you investigate?
5. A server suddenly becomes unreachable. How do you determine whether it's network, OS, or application related?

### CI/CD & DEPLOYMENT

6. Pipeline succeeds, but the new version isn't running in production. What do you check?
7. Deployment works in staging but fails in production. How do you investigate?
8. A deployment causes errors only during peak traffic. Rollback fixes it. What do you investigate next?
9. Your pipeline takes 30 minutes to complete. How would you identify the bottleneck?
10. A deployment strategy must achieve zero downtime. What approach would you use?

### KUBERNETES & CONTAINERS

11. Pods are Running, but users are getting 5xx errors. Where do you start?
12. A Pod repeatedly goes into CrashLoopBackOff. How do you troubleshoot it?
13. A Kubernetes node becomes NotReady. What do you investigate?
14. CPU and memory look normal, but application latency suddenly increases. What could be happening?
15. A container works locally but fails after deployment. How do you find the difference?

### CLOUD, IAC & PRODUCTION

16. Terraform shows no drift, but someone manually changed infrastructure. How do you investigate?
17. Infrastructure provisioning succeeds, but the application cannot communicate with another service. What do you check?
18. Monitoring shows everything healthy, but customers are reporting failures. How do you approach the incident?
19. An incident generates thousands of alerts at once. How do you identify the primary failure?
20. Deployments are getting faster, but production incidents are increasing. What would you change?

<a id="section-13"></a>
## HCLTech DevOps

### Technical Round (45–60 mins)

1. CI/CD pipeline design - explain your multi-env setup (Dev/Stage/Prod).
2. Jenkins pipeline failing randomly - how would you debug it?
3. Integrating SonarQube + Trivy + Slack in Jenkins - real-time quality flow.
4. Docker image too large - how do you optimize it for production?
5. K8s rolling updates via YAML - zero downtime approach.
6. Terraform state conflicts - how do you prevent and recover?
7. Dynamic infra creation + auto-destroy - how would you automate it?
8. Secrets management - Terraform + AWS Secrets Manager combo.
9. Centralized monitoring for multi-cluster K8s - your toolchain?
10. Git branching & release strategy - how do you handle parallel changes?

### HR Round (10–15 mins)

- Production issue resolution example
- Team collaboration & ownership
- Global client coordination
- Career motivation for HCL
Want to prepare with real company-level scenarios?

<a id="section-14"></a>
## DevOps Questions — Day 1/30

❓ The question:
"A Linux server is running at 100% CPU. How do you find out why?"

This one is asked in almost every DevOps interview. The interviewer isn't checking if you know one command. They are checking how you think under pressure.

**❌** A weak answer:
"I would restart the server."
That hides the problem, loses evidence, and it comes back an hour later.

**✅** A strong answer, step by step:

1. Confirm it: run top or htop. Check the load average, and whether CPU is user, system or iowait
2. Find the process: sort by CPU with top, or run ps aux --sort=-%cpu | head
3. Look inside it: check threads with top -H -p `<PID>`, and open files with lsof -p `<PID>`
4. See what it is doing: strace -p `<PID>` for system calls, or perf top for hot code paths
5. Check the logs: journalctl and the app logs around the time it started
6. Correlate: did a deploy, a cron job or a traffic spike happen at that moment?
7. Fix, then prevent: roll back or scale out first, then add an alert and a CPU limit

**💡** Pro tip that impresses interviewers:
High CPU is not always CPU work. If iowait is high, the real problem is a slow disk or network, and more CPU won't help. Say this out loud.

**🔁** Likely follow-up:
"What if the load average is high but CPU usage looks low?"
Hint: think about processes stuck waiting on disk or locks.

**🎯** Key takeaway:
Show a method: confirm, isolate, investigate, fix, prevent. A calm process beats a clever guess.

<a id="section-15"></a>
## PwC - Senior DevOps Engineer

Experience: 8–12+ Years

1. What is SonarQube and how does it work?
2. How would you reduce the build time of your pipeline?
3. What is a feature flag in application deployments?
4. There is a web application, and it's not working. How would you troubleshoot and which areas would you look into?
5. What are private and public subnets?
6. If you have to host a web application, in which subnet would you host it?
7. How would you secure your web application hosted in a public subnet?
8. How will the application be deployed on a Kubernetes cluster?
9. How many AWS accounts have you handled in your projects and what was your authentication strategy?
10. How can you convince your client to get rid of unattached EBS volumes by using Lambda functions on a weekly basis?
11. How does Lambda authorization work? How is it authorized to the EC2 instances?
12. What are all the permissions you feel you need to give to your Lambda role?
13. What is the easiest way to move the EC2 instances from a sandbox account to a production account?
14. Your client has the same accounts with different CIDR blocks, different VPCs, and different regions. How can you make secure communication between these within a private network?
15. What is the easiest way to restrict people from using different regions?
16. To create a load balancer and auto scalers in Terraform, what components will you put under tfvars as variables?
17. Before you start working on the configuration of LB, Auto Scalers, and VPC, what are the questions you would ask your clients?
18. You are managing 8 AWS accounts and one is for global users like a POC account. How can you reduce the cost for that account? What are the steps you take?
19. Can you please explain the ideal pipeline using Groovy code?
20. How will your pipeline be authenticated to your Kubernetes cluster?
21. Explain Helm which you have done in your project. How and for what did you use Helm?

<a id="section-16"></a>
## Atlassian - Platform / DevOps Engineer

Role: Platform / DevOps Engineer
Experience Required: 5–9 Years
Interview Mode: Virtual
Interview Date: 8 December 2026

- 1. Linux + Shell Scripting
- 1. How do you investigate a p99 latency spike that p50 doesn't show?
- 2. Write a Bash script to tail logs and alert when an error pattern repeats.
- 2. Containers + Kubernetes
- 3. How do you debug a pod that passes readiness but drops requests?
- 4. How does the scheduler place pods and how do you influence it?
- 3. Reliability + SRE
- 5. Define SLI, SLO and error budget with a SaaS example.
- 6. How do you prevent a cascading failure?
- 7. How do you reduce toil through automation?
- 4. GitOps + Delivery
- 8. How does GitOps keep environments consistent?
- 9. How do you roll back when live state drifts from Git?
- 5. Cloud + Infrastructure
- 10. How do you design multi-region HA for a platform product?
- 11. How do you plan capacity for steady growth?
- 6. Terraform + IaC
- 12. How do you structure reusable modules across teams?
- 13. How do you manage state and drift?
- 7. Monitoring + Observability
- 14. How do you design alerting that pages only on real user impact?
- 15. How do you use the four golden signals?
- 8. Security + DevSecOps
- 16. How do you manage secrets and least privilege at scale?
- 17. How do you shift security left in delivery?
- 9. Scenario
- 18. A deploy keeps breaking in prod but not staging. How do you find the gap?
- 19. Write a script to health-check a service and restart it on failure.
- 20. Walk me through a postmortem: root cause and action items.

<a id="section-17"></a>
## PTC Experience

Position : Senior DevOps Engineer

### 1st Round

1. Explain your project architecture and CI/CD pipeline.
2. What is Docker? Difference between image and container?
3. What is Kubernetes? Explain its architecture.
4. What is a Pod, Service, and Deployment?
5. Difference between Rolling, Blue-Green, and Canary deployments.
6. What is Terraform? What is state file?
7. Difference between public and private subnets in AWS.
8. What is IAM? Difference between role and policy?
9. What is a Load Balancer and how does it work?
10. What is Git branching strategy?
11. How do you monitor applications in production?
12. What is DNS and how does it work?

### 2nd Round

1. How do you scale an application in Kubernetes?
2. How do you secure container images in Kubernetes?
3. What is the role of Amazon CloudFront in an architecture?
4. How do you design disaster recovery for Amazon RDS?
5. A developer cannot access a S3 bucket. What will you check?
6. You are facing latency issues in an EKS cluster. How do you troubleshoot?
7. AWS Lambda is failing internally. What are your debugging steps?
8. CI/CD pipeline is not able to connect to GitLab. What will you check?
9. Kubernetes is not able to expose a pod. What could be the issue?
10. Pods are running but users are getting 503 errors. How do you debug?
11. Terraform apply failed midway - how do you recover safely?
12. How do you handle secrets securely across multiple environments?

<a id="section-18"></a>
## Infosys – DevOps Engineer

1. What are your day-to-day activities in your current project?
2. How do you reduce Docker image size?
3. What is HPA in Kubernetes, and how do you implement it?
4. What branching strategy do you follow?
5. What is Pod Affinity in Kubernetes?
6. What is your team size?
7. How many Pods do you manage in your Kubernetes environment?
8. Explain Kubernetes architecture.
9. What is a Security Group, and what is its default traffic rule?
10. Explain a task or tool that you implemented from scratch.
11. What difficulties have you faced while building Docker images?
12. Why do we use Terraform?
13. What Terraform modules have you used?
14. What Kubernetes-related tasks do you perform in your project?
15. What tools do you use in your current project?
16. Give a brief overview of your client project.
17. How do you set up a Prometheus dashboard?
18. How is monitoring data collected by Prometheus?
19. What alerts have you configured in Grafana?
20. Do you have experience with Python scripting?

<a id="section-19"></a>
## Oxcytech – DevOps Engineer

1. What happens when two engineers execute `terraform apply` simultaneously?
2. How do you troubleshoot unexpected resource deletions or creations during concurrent Terraform execution?
3. Your Docker images are 2–3 GB, builds are slow, and images have security vulnerabilities. How would you optimize them?
4. What is a multi-stage Docker build?
5. What are the real benefits of multi-stage builds?
6. All servers are healthy, CPU and memory are normal, but users cannot access the website. How would you troubleshoot?
7. Your AWS bill suddenly increases from ₹2 lakh to ₹5 lakh. How would you investigate?
8. Jenkins pipeline and deployment are successful, but the application is broken. How would you identify the root cause?

<a id="section-20"></a>
## General Questions

1. Explain how CI/CD works end-to-end in a production environment.
2. Difference between Blue-Green and Canary deployments - when do you use each?
3. How does Kubernetes schedule a Pod? Walk me through the control-plane process.
4. How do you debug a CrashLoopBackOff or pending pod in Kubernetes?
5. What happens when a Terraform apply fails halfway?
6. How do you handle secrets securely in Kubernetes or Terraform?
7. Explain state locking in Terraform - why is it important?
8. How would you design logging and monitoring for a microservices architecture?
9. How do you reduce AWS costs without compromising performance?
10. How do you secure a CI/CD pipeline?
11. What is GitOps and how is it different from traditional CI/CD?
12. How would you recover from a failed deployment in production?
13. Explain the difference between service mesh (Istio/Linkerd) and an ingress controller.
14. How do containers communicate inside Kubernetes?
15. What’s the difference between ReplicaSet, Deployment and StatefulSet?
16. When would you use SQS over Kafka or vice-versa?
17. Explain horizontal vs vertical scaling in real infra scenarios.
18. Describe how you’d set up observability (logs, metrics, traces).
19. What’s the difference between mutable and immutable infrastructure?
20. Your service goes down at 2 AM. How do you approach troubleshooting?

<a id="section-21"></a>
## Kubernetes Real-world scenarios that separate good engineers from great ones:

1. Your pod is stuck in CrashLoopBackOff. How do you debug and fix it?
2. How do you perform zero-downtime deployments in Kubernetes?
3. Your service is not accessible externally - where do you start troubleshooting?
4. Explain how you’d handle a failed rollout during a deployment.
5. How would you optimize resource requests and limits in a production cluster?
6. How do you secure secrets in Kubernetes?
7. A node went down suddenly - what happens to the pods running on it?
8. How do you handle database credentials rotation in Kubernetes?
9. What’s your strategy for backup and restore in a cluster?
10. How do you implement auto-scaling when traffic fluctuates heavily?

<a id="section-22"></a>
## Qualcomm – AWS DevOps Engineer

1. How much do you rate yourself in AWS out of 10?
2. What is the difference between Security Group vs NACL?
3. What is the difference between Connection Refused vs Connection Timed Out?
4. What are the different scaling policies?
5. What type of Load Balancer are you using in your project?
6. What is the maximum size that we can store in an S3 bucket?
7. What is the VPC architecture that you are using in the project?
8. What is the difference between VPC Peering vs Transit Gateway? When do you use them?
9. A user has EC2 Full Access. He is not able to log in to EC2. What do you check?
10. What are the different EBS volume types that you are using in your project?
11. What instance type are you using in the project?
12. What is a DB subnet group?
13. What is the database backup strategy that you are following in the project?
14. An EBS volume is not encrypted. How do you encrypt it?
15. Different between CMD vs ENTRYPOINT.
16. Docker restart policies.
17. Bridge network vs Host network.
18. Difference between count vs for_each.
19. Difference between modules vs workspaces.
20. Are you going to write the modules from scratch?
21. What is the VPC CIDR that you are using in the project?
22. What is the difference between sudo su vs sudo su -?
23. Linux server is down. What do you check?
24. Where do you store your Docker images?
25. What are lifecycle rules in Terraform?
26. I have an EC2 instance that I created through Terraform. I enabled termination protection for the EC2 instance. If I delete the instance using terraform destroy, what will happen?
27. Where do you store the state file?
28. What happens if someone deletes the object that contains the state file?
