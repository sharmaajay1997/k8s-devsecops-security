🔐 Kubernetes Pentesting & Hardening (DevSecOps Project)
📌 Overview
This project demonstrates a real-world Kubernetes security assessment using a CEH (ethical hacking) approach and applying DevSecOps hardening techniques.

🎯 Objective
To simulate an attack on a Kubernetes cluster and implement security controls to prevent exploitation.

🔴 Attack Simulation (Red Team)
Gained shell access into container using kubectl exec
Performed reconnaissance (whoami, id)
Discovered exposed service account token
Identified potential privilege escalation paths
🔵 Defense Implementation (Blue Team)
Implemented RBAC with least privilege access
Disabled privilege escalation using securityContext
Applied Network Policies to restrict pod communication
🛠 Tools & Technologies
Kubernetes (Docker Desktop)
kubectl
YAML configurations
🔐 Security Enhancements
Reduced attack surface using RBAC
Prevented root access in containers
Restricted lateral movement via network policies
💡 Key Learnings
Kubernetes attack surface is often underestimated
Service account tokens can be exploited if not secured
RBAC and network policies are critical for cluster security
🚀 Outcome
Successfully simulated Kubernetes attack scenarios
Implemented production-level security controls
Applied DevSecOps practices in real environment
