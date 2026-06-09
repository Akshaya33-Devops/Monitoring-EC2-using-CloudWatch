# 🟣📊 Project 40: Monitoring EC2 using CloudWatch

## 🧠 What is this project?

In this project, we will monitor an EC2 instance using AWS CloudWatch.  
CloudWatch helps us track server performance like CPU usage, network activity, and system health in real time.

This is very important in real-world DevOps work because it helps detect server problems early.

---

## 🎯 Purpose of this project

- Monitor EC2 performance
- Track CPU usage and system health
- Set alerts for high usage
- Learn AWS monitoring system
- Understand DevOps monitoring basics

---

## 🛠️ AWS Services Used

- Amazon EC2 → Virtual server for running applications  
- Amazon CloudWatch → Monitoring and metrics service  
- Amazon SNS → Sends email alerts when alarms trigger  

---

## 📌 Step-by-step Implementation

### Step 1: Create EC2 Instance
- Go to AWS Console
- Open EC2 service
- Click “Launch Instance”
- Choose Ubuntu or Amazon Linux
- Launch the instance

---

### Step 2: Enable Monitoring
- Select your EC2 instance
- Go to Monitoring tab
- View basic metrics (CPU, network, disk)

---

### Step 3: Open CloudWatch
- Search and open CloudWatch
- Go to Metrics section
- Select EC2 metrics

---

### Step 4: View Metrics
- Check CPU Utilization
- Check Network In/Out
- Observe system performance

---

### Step 5: Create Alarm
- Go to Alarms in CloudWatch
- Click Create Alarm
- Select EC2 CPU Utilization
- Set threshold (example: CPU > 70%)
- Choose action: Send notification

---

### Step 6: Create SNS Notification
- Open Amazon SNS
- Create a topic
- Subscribe your email
- Confirm subscription

---

## 🚨 Expected Result

- EC2 performance is monitored
- CloudWatch shows real-time metrics
- Alarm triggers when CPU is high
- Email notification is sent via SNS

---

## 📈 Real-world Use Case

If a website becomes slow due to high traffic:
- CloudWatch detects high CPU usage
- Alarm gets triggered
- DevOps team gets email alert
- They fix the issue quickly

---

## ✅ Outcome

After completing this project, you will learn:

- How AWS monitoring works
- How DevOps teams track system health
- How to set alerts for servers
- Basics of CloudWatch and SNS integration