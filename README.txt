# 🚀 AWS 3-Tier Architecture Project

This project demonstrates the deployment of a **production-style 3-tier application** on AWS using:

- **Web Tier** – Public EC2 + Internet Facing Load Balancer  
- **App Tier** – Private EC2 + Internal Load Balancer + Auto Scaling  
- **Database Tier** – Private Multi-AZ RDS/Aurora  
- **S3, IAM, VPC, NAT Gateway, Route Tables, Security Groups**

This is a complete end-to-end cloud architecture similar to real-world deployments.

---

## 📌 Architecture Diagram

(Place your diagram inside `/architecture/high-level-architecture.png`)

```
/architecture/high-level-architecture.png
```

---

## 📁 Project Structure

```
aws-3-tier-architecture/
├── README.md
├── architecture/
├── notes/
└── screenshots/
```

---

## 🧱 1. S3 + IAM Setup  
Documentation → `/notes/01-s3-and-iam.md`

- Created S3 bucket to store application code
- Created IAM Role for EC2 with:
  - **AmazonSSMManagedInstanceCore**
  - **S3ReadOnlyAccess**
- Attached IAM role to EC2 for secure access (no hardcoded keys)

---

## 🌐 2. VPC + Subnets  
Documentation → `/notes/02-vpc-and-subnets.md`

- VPC CIDR: **10.0.0.0/16**
- 6 subnets across 2 AZs:
  - Public Web (2)
  - Private App (2)
  - Private DB (2)
- Internet Gateway for public access  
- NAT Gateway for private outbound Internet

---

## 📡 3. Route Tables  
Documentation → `/notes/03-route-tables.md`

- Public Route Table → IGW  
- App Route Table → NAT Gateway  
- DB Route Table → No Internet route  

Each subnet is associated with the correct route table.

---

## 🔐 4. Security Groups  
Documentation → `/notes/04-security-groups.md`

Security layers include:

### **Internet Load Balancer SG**
- Allows HTTP traffic from user

### **Web Tier SG**
- Allows traffic only from Load Balancer SG

### **Internal LB SG**
- Only accepts traffic from Web Tier SG

### **App Tier SG**
- Allows only traffic from Internal LB

### **Database SG**
- MySQL (3306) allowed only from App Tier SG  
- No public access

This follows **Zero Trust / Least Privilege**.

---

## 🗄 5. RDS / Database Tier  
Documentation → `/notes/05-database-setup.md`

- Created DB Subnet Group  
- Launched Multi-AZ RDS/Aurora  
- Database accessible only from App EC2  
- Private subnets only (no IGW)

---

## ⚙️ 6. App Tier Setup  
Documentation → `/notes/06-app-tier.md`

- EC2 launched in private subnets  
- Connected using SSM  
- Installed software stack
- Pulled code from S3  
- Configured DB connection  
- Created AMI for scaling

---

## 🔁 7. Load Balancers + Auto Scaling  
Documentation → `/notes/07-loadbalancer-autoscaling.md`

### Web Layer:
- Internet Facing Application Load Balancer

### App Layer:
- Internal Load Balancer  
- Launch Template  
- Auto Scaling Group (min/max capacity)

Traffic Flow:

**User → Public ALB → Web EC2 → Internal ALB → App EC2 → RDS**

---

## 🏁 Final Outcome

You successfully deployed:

✔ Highly Available Architecture  
✔ Fault Tolerant App Tier  
✔ Secure Database Tier  
✔ Scalable Web & App Tier  
✔ S3 + IAM + VPC + Routing + Security + ALB + ASG + RDS  

This is a **complete industry-level AWS cloud project** suitable for:

- GitHub portfolio  
- Resume “Cloud Project”  
- Interviews  

---

## ✨ Author
Cloud Project by **[Your Name]**

Feel free to connect or raise issues!
