# Special Issues

## Project Information

- **Project:** Fitcheck Project 1 Part 2
- **Application:** FitCheck
- **Cloud Platform:** AWS Academy Learner Lab
- **AWS Service:** Amazon EC2
- **GitHub Repository:** [FitCheck Project 1 Part 2](https://github.com/pracheepatil/Fitcheck-Project1-Part2)

## Purpose

This page explains the two special issues related to stopping, restarting, and rebooting an Amazon EC2 instance.

The topics covered are:

1. What happens when an EC2 instance stops running?
2. How can an EC2 instance be saved, restored, or duplicated?
3. What happens when an EC2 instance is rebooted?
4. How can a stable public URL be maintained?
5. What costs are involved?
6. Can these actions be performed in AWS Academy Learner Lab?

---

# Special Issue 1: What Happens When an EC2 Instance Stops Running?

## Difference Between Stop, Reboot, and Terminate

Amazon EC2 has three different actions:

| Action | Description | Data and IP Address |
|---|---|---|
| **Reboot** | Restarts the operating system while keeping the instance on the same host | EBS data and private IP remain; public IP normally remains |
| **Stop and Start** | Shuts down the instance and starts it again later | EBS data remains; automatically assigned public IPv4 may change |
| **Terminate** | Permanently deletes the instance | Instance data and resources may be permanently deleted |

Stopping an instance is different from terminating it. A stopped EC2 instance can normally be started again. A terminated instance cannot normally be recovered unless a backup, snapshot, or AMI was created.

## What Happens When an Instance Is Stopped?

When an EC2 instance is stopped:

- The operating system shuts down.
- Data stored in RAM is lost.
- Data stored on temporary instance-store disks can be lost.
- Data stored on Amazon EBS volumes normally remains.
- The EC2 instance itself remains available to start again.
- The automatically assigned public IPv4 address can change after the instance is started.
- The private IP address normally remains associated with the network interface.
- EC2 compute charges stop while the instance is stopped.
- EBS volume and snapshot storage charges can continue.

The FitCheck project files stored on the EBS root volume remain available after a normal stop and start. However, unsaved information in memory and temporary instance-store data should not be assumed to survive.

## What Data Is Lost?

The following information can be lost when the instance stops:

- Unsaved data stored in RAM
- Temporary files stored on instance-store volumes
- Processes that were running
- Temporary session information
- The automatically assigned public IPv4 address

The following information normally persists:

- Files stored on the EBS root volume
- Files stored on attached EBS volumes
- Installed software stored on the EBS volume
- Docker files stored on the EBS volume
- The private IPv4 address

## How to Protect the EC2 Instance

To protect the server and application, backups should be created before stopping or terminating the instance.

The main backup options are:

1. Create an Amazon Machine Image (AMI).
2. Create an EBS snapshot.
3. Copy important files to Amazon S3.
4. Store the source code in GitHub.
5. Use an Elastic IP address for a stable public address.

---

# Creating an AMI Backup

An Amazon Machine Image, also called an AMI, is a reusable image of an EC2 instance. It can include:

- The operating system
- Installed software
- Application files
- Docker configuration
- EBS volume data
- Server settings

An AMI can be used to launch a new EC2 instance that is similar to the original instance.

## Creating an AMI from the EC2 Console

The following steps were used to create an AMI:

1. Open the AWS Academy Learner Lab.
2. Start the lab.
3. Open the AWS Console.
4. Open the **EC2** service.
5. Select **Instances**.
6. Select the FitCheck EC2 instance.
7. Select **Actions**.
8. Select **Image and templates**.
9. Select **Create image**.
10. Enter an image name, such as `fitcheck-backup-ami`.
11. Add a description.
12. Select **Create image**.
13. Open **AMIs** in the EC2 navigation menu.
14. Confirm that the AMI is available.


Steps:

1. Open the EC2 Console.
2. Select **AMIs**.
3. Select the `fitcheck-backup-ami`.
4. Select **Launch instance from AMI**.
5. Choose an available instance type.
6. Select or create a key pair.
7. Select a security group.
8. Allow HTTP traffic on port 80.
9. Launch the new instance.
10. Wait for the instance to enter the running state.
11. Connect to the new instance using SSH.
12. Confirm that the FitCheck files and Docker configuration are available.

## Restoring Data Using an EBS Snapshot

An EBS snapshot is a point-in-time backup of an EBS volume.

A snapshot can be used to:

- Preserve application data
- Restore an EBS volume
- Create a new volume
- Recover files after a problem
- Attach the restored volume to another EC2 instance

AWS EBS snapshots are incremental, which means that after the first snapshot, only changed blocks are stored.

## Using Amazon S3 for Backup

Important files can also be copied to Amazon S3. Examples include:

- Project source code
- Docker files
- Configuration files
- Database backups
- Deployment documentation
- Application assets

The GitHub repository was used to preserve the FitCheck source code. An AMI or EBS snapshot can preserve the EC2 server environment.

An EBS-backed AMI is stored and managed by AWS using EBS snapshots. It is not necessary to manually copy the AMI files into a personal S3 bucket for normal AMI restoration.

---

# Cost Considerations for Special Issue 1

The following costs may apply:

| Resource | Cost Consideration |
|---|---|
| Running EC2 instance | Compute charges while the instance is running |
| Stopped EC2 instance | Usually no compute charge, but attached EBS storage continues charging |
| EBS volume | Storage charges continue while the volume exists |
| EBS snapshot | Snapshot storage charges apply |
| AMI | AMI-related EBS snapshots can create storage charges |
| S3 | Storage and data transfer charges may apply if files are stored in S3 |
| Public IPv4 address | AWS charges for public IPv4 addresses according to current AWS pricing |
| Elastic IP address | Public IPv4 charges apply whether associated or idle |

The AWS Academy Learner Lab may provide credits or restrict certain services. The exact cost depends on the Learner Lab account and AWS Region.

To avoid unnecessary charges:

- Stop the EC2 instance when it is not being used.
- Delete unused EBS volumes.
- Delete old snapshots and AMIs when they are no longer needed.
- Release unused Elastic IP addresses.
- Stop the Learner Lab session when the work is complete.

---

# Special Issue 2: What Happens When an EC2 Instance Is Rebooted?

## Reboot Behavior

A reboot restarts the operating system on the same EC2 instance.

When an instance is rebooted:

- The instance remains on the same host in most situations.
- The operating system restarts.
- The EBS data remains.
- The private IPv4 address remains.
- The public IPv4 address normally remains.
- The Docker container may need to be started again unless it is configured to restart automatically.
- EC2 billing continues during the reboot.

A reboot is similar to restarting a regular computer. It is not the same as stopping and starting the instance.

## Important Difference: Reboot Versus Stop and Start

| Operation | Public IP Result |
|---|---|
| Reboot | Public IP normally remains the same |
| Stop and start | Automatically assigned public IPv4 address can change |
| Terminate and create a new instance | New public IP address is normally assigned |
| Elastic IP attached | Stable public IP can be maintained |

---

# What Happens to the Website URL?

The website was accessed using the EC2 public IPv4 address:

```text
[http://YOUR_EC2_PUBLIC_IPV4](http://52.45.53.193)
```

If the EC2 instance is stopped and started, the automatically assigned public IPv4 address may change. This means that the old website URL may no longer work.

The Docker container and website files may still be available, but the public address used to reach the server may be different.

---

# Options for Publishing a Stable Public URL

## Option 1: Use an Elastic IP Address

An Elastic IP address is a static public IPv4 address that can be associated with the EC2 instance.

The Elastic IP can remain the same when the instance is stopped and started, as long as it is correctly associated with the instance or network interface.

Steps:

1. Open the EC2 Console.
2. Select **Elastic IPs**.
3. Select **Allocate Elastic IP address**.
4. Select **Allocate**.
5. Select the new Elastic IP address.
6. Select **Actions**.
7. Select **Associate Elastic IP address**.
8. Select the FitCheck EC2 instance.
9. Select **Associate**.
10. Use the Elastic IP address to access the website.

The website URL would then be:

```text
http://YOUR_ELASTIC_IP
```

## Option 2: Use a Domain Name

A domain name can be connected to an Elastic IP address using DNS.

For example:

```text
www.example.com
```

The DNS record would point to:

```text
YOUR_ELASTIC_IP
```

A domain name was not required for this project. The EC2 public IPv4 address was used to demonstrate the deployed website.

## Option 3: Update the Published URL

If an Elastic IP cannot be used in the Learner Lab, the new public IPv4 address can be found in the EC2 Console after the instance starts.

The Wiki page and PDF can then be updated with the new URL.

---

# Fees for Public IP Addresses and Elastic IP Addresses

AWS charges for public IPv4 addresses. This includes public IPv4 addresses automatically assigned to EC2 instances and Elastic IP addresses.

Potential charges include:

- Public IPv4 address associated with a running instance.
- Elastic IP address associated with a running instance.
- Elastic IP address that is not associated with a resource.
- Elastic IP address associated with a stopped instance.
- Data transfer and related AWS services.

The exact rate depends on the AWS Region and current AWS pricing.

---

# Can This Be Done in AWS Academy Learner Lab?

The answer depends on the permissions and restrictions configured for the specific AWS Academy Learner Lab.

The following activities are generally possible when the required permissions are available:

- Create an EC2 instance.
- Stop and start an EC2 instance.
- Reboot an EC2 instance.
- Create an AMI.
- Create an EBS snapshot.
- Create and associate an Elastic IP.
- Configure security group rules.
- Install Docker on Ubuntu.

However, AWS Academy Learner Lab may restrict:

- Certain AWS services.
- Some instance types.
- Elastic IP allocation.
- AMI creation or copying.
- Resource quotas.
- Maximum running instances.
- Available AWS Regions.
- Total lab credits and lab time.

---

# Final Answers

## Answer to Special Issue 1

When an EC2 instance stops, RAM data and temporary instance-store data can be lost. Data stored on EBS volumes normally remains. The EC2 instance can be started again, but the automatically assigned public IPv4 address may change.

To protect the instance, an AMI, EBS snapshot, GitHub backup, or S3 backup can be created. An AMI can later be used to restore or duplicate the EC2 instance.

The costs may include EBS storage, EBS snapshot storage, AMI-related snapshot storage, S3 storage, data transfer, and public IPv4 address charges. The EC2 compute charge normally stops while the instance is stopped.

## Answer to Special Issue 2

A normal reboot restarts the operating system and normally keeps the same public IP address. A stop-and-start operation can assign a new public IPv4 address.

If the website must have a stable public address, an Elastic IP can be associated with the instance. A domain name can also point to the Elastic IP.

Elastic IP and public IPv4 charges may apply. In AWS Academy Learner Lab, the ability to create AMIs, EBS snapshots, and Elastic IPs depends on the permissions and restrictions of the lab environment.
