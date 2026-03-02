# **AWS Auto Scaling Group with Application Load Balancer**

## **Introduction :**

 This project demonstrates how to design and deploy an AWS architecture using a single Application Load Balancer (ALB) with three Target Groups and hree Auto Scaling Groups (ASG) named Home, Mobile, and Laptop.

Each Auto Scaling Group uses a different scaling strategy:
- **Home** – Dynamic Auto Scaling (CPU-based)
- **Mobile** – Static Auto Scaling (Fixed capacity)
- **Laptop** – Scheduled Auto Scaling (Time-based)

---

## **Architecture Diagram:**

![myimg](./img/vpc4.jpeg)


---

## **AWS Services Used :**

- Amazon EC2
- Application Load Balancer (ALB)
- Auto Scaling Group (ASG)
- Target Groups
- Launch Template
- Amazon VPC
- Security Groups

---

## **Step-by-Step Implementation:**


#### Step 1: Create Launch Template

* Go to EC2 → Launch Templates → Create Launch Template
![myimg](./img/Screenshot%20(85).png)

#### **Step 2. Add User Data:** 
* Home User Data (Dynamic ASG)

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Response from $(hostname)</h1>" > /var/www/html/index.html
```
* Mobile User Data (Static ASG)
```bash
#!/bin/bash
sudo yum update -y 
sudo yum install -y httpd 
sudo systemctl start httpd sudo systemctl enable httpd
sudo mkdir /var/www/html/mobile 
echo "<h1>This is mobile page $(hostname -f)</h1>" > /var/www/html/mobile/index.html
```
* Laptop User Data (scheduled ASG)
```bash
#!/bin/bash
sudo yum update -y 
sudo yum install -y httpd 
sudo systemctl start httpd 
sudo systemctl enable httpd
sudo mkdir /var/www/html/laptop 
echo "<h1>This is laptop page $(hostname -f)</h1>" > /var/www/html/laptop/index.html
```



#### **Step 3. Create Target Groups**

**Create three Target Groups:**

1. Home-TG

    Protocol: HTTP

     Port: 80
<br>
2. Mobile-TG

     Protocol: HTTP

   Port: 80
   <br>

3. Laptop-TG

    Protocol: HTTP

    Port: 80





---

#### **Step 4. Create Application Load Balancer**

1. Go to EC2 → Load Balancers → Create Load Balancer


 2. Select Application Load Balancer


4. Select public subnets


5. Attach ALB Security Group


6. Listener: HTTP on port 80
![myimg](./img/Screenshot%20(81).png)



---

#### **Step 5: Configure Listener Rules**

Default rule → Home Target Group

Add rules:

Path /mobile* → Mobile Target Group

Path /laptop* → Laptop Target Group
![myimg](./img/Screenshot%20(80).png)



---

#### **Step 6: Create Auto Scaling Groups**

**6.1 Home Auto Scaling Group (Dynamic)**

* Attach Launch Template

* Attach Home-TG

* Min: 1 | Desired: 1 | Max: 4

* Scaling policy:

  * Target tracking

  * Average CPU Utilization = 50%




---

**6.2 Mobile Auto Scaling Group (Static)**

* Attach Launch Template

* Attach Mobile-TG

* Min: 2 | Desired: 2 | Max: 2

No scaling policy (fixed capacity)



---

**6.3 Laptop Auto Scaling Group (Scheduled)**

* Attach Launch Template

* Attach Laptop-TG

* Min: 1 | Desired: 1 | Max: 3

* Scheduled actions: Requrrence
  * cron - 00 12 21-30 9 *
  * Start Date: 2026/09/21 
  * Start Time: 12:00 etc/UTC



---

## **Testing :**

Access ALB DNS name in browser:

/ → Home Auto Scaling Group

/mobile → Mobile Auto Scaling Group

/laptop → Laptop Auto Scaling Group
![myimg](./img/mobile1.png)
![myimg](./img/mobile2.png)






---

## **Conclusion :**

This project shows how a single Application Load Balancer can manage multiple applications using different Auto Scaling strategies. It improves availability, scalability, and cost optimization by applying the right scaling method for each workload.