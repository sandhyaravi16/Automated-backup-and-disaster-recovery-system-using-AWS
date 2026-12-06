# Automated-backup-and-disaster-recovery-system-using-AWS

##  Project Overview

This project implements an automated backup and disaster recovery solution using AWS Backup to protect EC2 instance data.

AWS Backup automatically creates backups of EC2 instances based on a configured backup plan. These backups are stored as recovery points in an AWS Backup Vault. If data loss or instance failure occurs, the recovery points can be used to restore the EC2 instance and recover important data.

##  Project Objectives

- Automate EC2 instance backups using AWS Backup.
- Protect important application and system data.
- Store backups securely in AWS Backup Vault.
- Configure scheduled backup plans.
- Restore EC2 instances using recovery points.
- Implement a basic disaster recovery solution.

##  AWS Services Used

 Service and their  Purpose 

 Amazon EC2  - Hosts the virtual server and application 
 Amazon EBS - Provides persistent storage for EC2 
 AWS Backup - Automates backup operations 
 Backup Plan -Defines backup schedule and retention 
 Backup Vault - Stores backup recovery points 
 IAM - Manages backup and restore permissions 

##  Architecture


       Amazon EC2 Instance
                |
                v
          Amazon EBS
                |
                v
        AWS Backup Plan
                |
                v
       Automated Backup Job
                |
                v
        AWS Backup Vault
                |
                v
          Recovery Point
                |
                |
        Disaster Recovery
                |
                v
       Select Recovery Point
                |
                v
          Restore Backup
                |
                v
       New EC2 Instance
                |
                v
       Verify Data & Application


 Implementation Steps

### 1. Launch EC2 Instance
- Launch an EC2 instance using an Amazon Machine Image (AMI).
- Configure instance type, key pair and security group.
- Configure EBS storage.

### 2. Create AWS Backup Vault
- Open the AWS Backup console.
- Navigate to Backup Vaults.
- Create a new backup vault.
- Configure encryption settings.

### 3. Create AWS Backup Plan
- Navigate to Backup Plans.
- Create a new backup plan.
- Configure the backup schedule (daily backup).
- Select the backup vault.
- Configure backup retention period.

### 4. Assign EC2 Instance
- Create a resource assignment.
- Select the required EC2 instance.
- Configure the appropriate IAM role.
- Associate the resource with the backup plan.

### 5. Execute Automated Backup
- AWS Backup executes backups according to the configured schedule.
- Backup jobs create recovery points.
- Recovery points are stored in the Backup Vault.
- Monitor backup job status in the AWS Backup console.

### 6. Perform Disaster Recovery
- Navigate to Protected Resources.
- Select the EC2 instance.
- Choose an available recovery point.
- Select Restore.
- Configure the required EC2 settings.
- Start the restoration process.

### 7. Verify Restoration
- Check the restored EC2 instance.
- Connect to the instance.
- Verify application files and data.
- Confirm that the application works correctly.

##  Project Workflow

1. EC2 instance stores application and system data in EBS volumes.
2. AWS Backup Plan schedules automated backups.
3. AWS Backup creates recovery points.
4. Recovery points are stored in AWS Backup Vault.
5. During a disaster, select the required recovery point.
6. Restore the EC2 instance.
7. Verify the recovered data and application.

##  Key Concepts Learned

- Amazon EC2 and EBS storage.
- AWS Backup configuration.
- Backup Plans and Backup Vaults.
- Automated backup scheduling.
- Recovery Points.
- IAM permissions.
- EC2 restoration and disaster recovery.

##  Expected Outcome

- Automated EC2 backups.
- Secure storage of recovery points.
- Scheduled backup management.
- Successful EC2 restoration.
- Improved data protection and recovery capabilities.

##  Conclusion

This project demonstrates how AWS Backup can be used to automate EC2 backups and implement disaster recovery. It provides practical experience with AWS storage, backup management, IAM permissions, and recovery operations.

## Project Demo

https://drive.google.com/file/d/1UdJpmajJ5ZDpmg1iyNTmF5baxDyn5i9K/view?usp=sharing   

**Sandhya M**

