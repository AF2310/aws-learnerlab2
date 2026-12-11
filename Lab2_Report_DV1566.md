# DV1566 Introduction to Cloud Computing - Laboratory 2 Report

Group Number: Group 24  
Group Members: Max Dahlberg, Achilles Feratidis, Vincent Hawel  
Environment: aws academy learner lab (us-east-1, account 807798434177, ubuntu 22.04 lts, t2.micro)  
Dates: Initial setup and cli/benchmark runs on 2026-12-05; screenshots and verification re-runs captured on 2026-12-11  

---

## 1. Security Group and VPC Configuration (Task 1)

### 1.1 VPC, Subnets, and Route Tables

First we checked our aws login and looked at the default vpc (vpc-083a78c7a0eb0ac44) and what subnets were already in it before making our own public and private subnets.

```powershell
PS C:\Users\moner\cloudlab1> aws sts get-caller-identity
{
    "UserId": "AROA3YFEJ5GATBFHXAEJ5:user5766709=acfe26@student.bth.se",
    "Account": "807798434177",
    "Arn": "arn:aws:sts::807798434177:assumed-role/voclabs/user5766709=acfe26@student.bth.se"
}

PS C:\Users\moner\cloudlab1> $VPC_ID = aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query "Vpcs[0].VpcId" --output text
PS C:\Users\moner\cloudlab1> $IGW_ID = aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values=$VPC_ID" --query "InternetGateways[0].InternetGatewayId" --output text
PS C:\Users\moner\cloudlab1> Write-Output "VPC_ID=$VPC_ID IGW_ID=$IGW_ID"
VPC_ID=vpc-083a78c7a0eb0ac44 IGW_ID=igw-0d5f142fb7fd0be91

PS C:\Users\moner\cloudlab1> aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query "Subnets[*].[SubnetId,CidrBlock,AvailabilityZone]" --output table
--------------------------------------------------------------
|                       DescribeSubnets                      |
+---------------------------+------------------+-------------+
|  subnet-009f4093e82f6bdc8 |  172.31.0.0/20   |  us-east-1d |
|  subnet-07adc2d3ed503f691 |  172.31.80.0/20  |  us-east-1a |
|  subnet-0ced9c25c0317c739 |  172.31.16.0/20  |  us-east-1b |
|  subnet-0e547b32b4bdfd6b1 |  172.31.48.0/20  |  us-east-1e |
|  subnet-0d8ad9c11c1668495 |  172.31.32.0/20  |  us-east-1c |
|  subnet-014dd4cd87f582e18 |  172.31.64.0/20  |  us-east-1f |
+---------------------------+------------------+-------------+
```

From the table above, we can see the default vpc (172.31.0.0/16) already had six /20 subnets taking ip ranges from 172.31.0.0 up to 172.31.95.255. Because of that, we chose 172.31.100.0/24 and 172.31.101.0/24 so they do not clash with the old ones. We also put both subnets in the same zone (us-east-1a) so our two machines can talk to each other fast without going between zones.

```powershell
PS C:\Users\moner\cloudlab1> $PUB_SUBNET = aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.31.100.0/24 --availability-zone us-east-1a --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Public-Subnet}]' --query "Subnet.SubnetId" --output text
PS C:\Users\moner\cloudlab1> $PRIV_SUBNET = aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 172.31.101.0/24 --availability-zone us-east-1a --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Private-Subnet}]' --query "Subnet.SubnetId" --output text
PS C:\Users\moner\cloudlab1> aws ec2 modify-subnet-attribute --subnet-id $PUB_SUBNET --map-public-ip-on-launch
PS C:\Users\moner\cloudlab1> Write-Output "PUB_SUBNET=$PUB_SUBNET PRIV_SUBNET=$PRIV_SUBNET"
PUB_SUBNET=subnet-0506cc550ee106f6e PRIV_SUBNET=subnet-09e658a745fc2f8e0

PS C:\Users\moner\cloudlab1> $PUB_RT = aws ec2 create-route-table --vpc-id $VPC_ID --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=Public-RT}]' --query "RouteTable.RouteTableId" --output text
PS C:\Users\moner\cloudlab1> aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID | Out-Null
PS C:\Users\moner\cloudlab1> aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_SUBNET | Out-Null
PS C:\Users\moner\cloudlab1> $PRIV_RT = aws ec2 create-route-table --vpc-id $VPC_ID --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=Private-RT}]' --query "RouteTable.RouteTableId" --output text
PS C:\Users\moner\cloudlab1> aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_SUBNET | Out-Null
PS C:\Users\moner\cloudlab1> Write-Output "PUB_RT=$PUB_RT PRIV_RT=$PRIV_RT"
PUB_RT=rtb-03a17a637ec9308dd PRIV_RT=rtb-0af14061efe0390fb
```

We turned on auto public ip for the public subnet (subnet-0506cc550ee106f6e) and linked it to the public route table (rtb-03a17a637ec9308dd) which sends 0.0.0.0/0 traffic to the internet gateway (igw-0d5f142fb7fd0be91). We need this so we can ssh in from our laptop and download ubuntu packages. For the private subnet (subnet-09e658a745fc2f8e0), we left auto public ip off and linked the private route table (rtb-0af14061efe0390fb) which only has the local vpc route 172.31.0.0/16 -> local. This means that no external client can reach the private machine directly, but it can still talk to our public subnet inside the vpc.

The console screenshots below were taken later on 2026-12-11 and show both subnets, their route tables, the public ip setting, and the internet gateway attached to our vpc:

![Public Subnet Details](02_vpc_public_subnet.png)

![Private Subnet Details](03_vpc_private_subnet.png)

![VPC Internet Gateway](04_vpc_internet_gateway.png)

### 1.2 Security Groups, Public EC2 Launch, and Lab2AMI

```powershell
PS C:\Users\moner\cloudlab1> $PUB_SG = aws ec2 create-security-group --group-name Public-EC2-SG --description "Allow SSH to public EC2" --vpc-id $VPC_ID --query "GroupId" --output text
PS C:\Users\moner\cloudlab1> aws ec2 authorize-security-group-ingress --group-id $PUB_SG --protocol tcp --port 22 --cidr 0.0.0.0/0 | Out-Null
PS C:\Users\moner\cloudlab1> Write-Output "PUB_SG=$PUB_SG"
PUB_SG=sg-0642c53703ff6113c

PS C:\Users\moner\cloudlab1> $UBUNTU_AMI = aws ec2 describe-images --owners 099720109477 --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" "Name=state,Values=available" --query "sort_by(Images, &CreationDate)[-1].ImageId" --output text
PS C:\Users\moner\cloudlab1> $PUB_ID = aws ec2 run-instances --image-id $UBUNTU_AMI --instance-type t2.micro --key-name vockey --security-group-ids $PUB_SG --subnet-id $PUB_SUBNET --monitoring Enabled=true --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Public-Client}]' --query "Instances[0].InstanceId" --output text
PS C:\Users\moner\cloudlab1> aws ec2 wait instance-running --instance-ids $PUB_ID
PS C:\Users\moner\cloudlab1> $PUB_IP = aws ec2 describe-instances --instance-ids $PUB_ID --query "Reservations[0].Instances[0].PublicIpAddress" --output text
PS C:\Users\moner\cloudlab1> $PUB_PRIV_IP = aws ec2 describe-instances --instance-ids $PUB_ID --query "Reservations[0].Instances[0].PrivateIpAddress" --output text
PS C:\Users\moner\cloudlab1> Write-Output "PUB_ID=$PUB_ID PUB_IP=$PUB_IP PUB_PRIV_IP=$PUB_PRIV_IP"
PUB_ID=i-057f0f217688116b0
PUB_IP=54.165.219.79 PUB_PRIV_IP=172.31.100.85
```

We chose a t2.micro ubuntu 22.04 lts machine (ami-055190852d0d98467) because it is free tier so we do not waste our 50 dollar lab credit. We also turned on detailed monitoring with --monitoring Enabled=true so cloudwatch saves data every 1 minute instead of 5 minutes. In the public security group (sg-0642c53703ff6113c), we only opened inbound tcp port 22 for ssh, and kept outbound open so apt-get and our test tools can send traffic out.

![Public EC2 Security Group](05_sg_public_ec2.png)

After that we connected with ssh, installed sysbench, apache2, and apache2-utils, checked that everything works, and saved an ami image named Lab2AMI. The ssh login screenshot below (taken later on 2026-12-11 after starting the vm again) shows ubuntu 22.04.5 lts, private ip 172.31.100.85 on eth0, and 26.2% used on the 7.57 gb root disk.

![SSH Login Banner on Public-Client](01_ssh_login_public_client.png)

```powershell
PS C:\Users\moner\cloudlab1> ssh -i "$env:USERPROFILE\Downloads\labsuser.pem" -o StrictHostKeyChecking=no ubuntu@54.165.219.79 "sudo apt-get update -qq && sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq sysbench apache2 apache2-utils && sysbench --version && apache2 -v && ab -V && sudo systemctl is-active apache2"
sysbench 1.0.20
Server version: Apache/2.4.52 (Ubuntu)
Server built:   2026-11-25T23:33:54
This is ApacheBench, Version 2.3 <$Revision: 1879490 $>
active

PS C:\Users\moner\cloudlab1> $AMI_ID = aws ec2 create-image --instance-id i-057f0f217688116b0 --name Lab2AMI --description "Lab 2 Ubuntu with sysbench and apache2" --no-reboot --query "ImageId" --output text
PS C:\Users\moner\cloudlab1> aws ec2 wait image-available --image-ids $AMI_ID
PS C:\Users\moner\cloudlab1> Write-Output "Lab2AMI is now available: $AMI_ID"
AMI_ID=ami-01ff99866125f5798
Lab2AMI is now available: ami-01ff99866125f5798
```

The output shows sysbench 1.0.20, apache 2.4.52, and apachebench 2.3 are installed and apache2 is active. Saving this custom ami (ami-01ff99866125f5798) is helpful because when we launch the web server in the private subnet for task 3, it already has all the software without needing internet access.

For task 3, we made the private security group (sg-09a76d4ac46fb118f) and started the web server inside the private subnet.

```powershell
PS C:\Users\moner\cloudlab1> $PRIV_SG = aws ec2 create-security-group --group-name Private-WebServer-SG --description "Allow HTTP and SSH from Public-EC2-SG" --vpc-id vpc-083a78c7a0eb0ac44 --query "GroupId" --output text
PS C:\Users\moner\cloudlab1> aws ec2 authorize-security-group-ingress --group-id $PRIV_SG --protocol tcp --port 80 --source-group sg-0642c53703ff6113c | Out-Null
PS C:\Users\moner\cloudlab1> aws ec2 authorize-security-group-ingress --group-id $PRIV_SG --protocol tcp --port 22 --source-group sg-0642c53703ff6113c | Out-Null
PS C:\Users\moner\cloudlab1> Write-Output "PRIV_SG=$PRIV_SG"
PRIV_SG=sg-09a76d4ac46fb118f

PS C:\Users\moner\cloudlab1> $WEB_ID = aws ec2 run-instances --image-id ami-01ff99866125f5798 --instance-type t2.micro --key-name vockey --security-group-ids $PRIV_SG --subnet-id subnet-09e658a745fc2f8e0 --monitoring Enabled=true --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=WebServer}]' --query "Instances[0].InstanceId" --output text
PS C:\Users\moner\cloudlab1> aws ec2 wait instance-running --instance-ids $WEB_ID
PS C:\Users\moner\cloudlab1> $WEB_IP = aws ec2 describe-instances --instance-ids $WEB_ID --query "Reservations[0].Instances[0].PrivateIpAddress" --output text
PS C:\Users\moner\cloudlab1> $WEB_DNS = aws ec2 describe-instances --instance-ids $WEB_ID --query "Reservations[0].Instances[0].PrivateDnsName" --output text
PS C:\Users\moner\cloudlab1> Write-Output "WEB_ID=$WEB_ID WEB_IP=$WEB_IP WEB_DNS=$WEB_DNS"
WEB_ID=i-07e62e0bc7155c959
WEB_IP=172.31.101.25 WEB_DNS=ip-172-31-101-25.ec2.internal
```

In the private security group (sg-09a76d4ac46fb118f), which you can see in the 2026-12-11 screenshot below, we only allowed inbound port 80 (http) and port 22 (ssh) coming from the public security group (sg-0642c53703ff6113c) instead of 0.0.0.0/0. So only our public ec2 machine can connect to the web server (172.31.101.25) inside the vpc.

![Private WebServer Security Group](06_sg_private_webserver.png)

---

## 2. Performance Test Results (Task 2 and Task 3)

### 2.1 Selected Performance Metrics and Why We Chose Them

We made a cloudwatch dashboard with 1-minute metrics (period: 60) after checking the ebs volume id of the public machine:

```powershell
PS C:\Users\moner\cloudlab1> $VOL_ID = aws ec2 describe-instances --instance-ids i-057f0f217688116b0 --query "Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.VolumeId" --output text
PS C:\Users\moner\cloudlab1> Write-Output "VOL_ID=$VOL_ID"
VOL_ID=vol-0df9e6ab1660af795

PS C:\Users\moner\cloudlab1> aws cloudwatch put-dashboard --dashboard-name Lab2-Dashboard --dashboard-body "file://$env:TEMP\lab2_dash_ebs.json"
{
    "DashboardValidationMessages": []
}
```

We chose cpu utilization from ec2 metrics on both machines so we can see when the 1 virtual cpu on t2.micro hits its limit during sysbench and apache load. For disk metrics, t2.micro uses ebs storage, so we had to pick volume read ops, volume write ops, volume read bytes, and volume write bytes from ebs metrics (vol-0df9e6ab1660af795) instead of normal ec2 disk metrics. Checking both ops and bytes helps us see the difference between lots of tiny 4k random writes and big sequential writes. For task 3, we added network in, network out, network packets in, and network packets out on the web server so we can see how much data and packets it sent during apachebench.

### 2.2 Task 2 Load Generation, Results, and Meaning (CPU and Disk)

To put heavy load on the cpu on 2026-12-05, we ran sysbench cpu with max prime 200000 and increased the threads from 1 up to 64. For the disk, we first checked free space with df -h /, then created a 2g set of 3 files and ran 4k random write tests for 30 seconds each with 1, 4, 8, 16, and 32 threads, and cleaned up the files after.

```powershell
PS C:\Users\moner\cloudlab1> ssh -i "$env:USERPROFILE\Downloads\labsuser.pem" ubuntu@54.165.219.79 "df -h /"
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       7.6G  2.0G  5.6G  27% /

PS C:\Users\moner\cloudlab1> @'
for each in 1 2 4 8 16 32 64; do
  echo "--- CPU Threads: $each ---"
  sysbench cpu --cpu-max-prime=200000 --num-threads=$each run | grep -E "events per second:|total time:|total number of events:|min:|avg:|max:|95th percentile:"
done
mkdir -p ~/disktest && cd ~/disktest
sysbench fileio --file-total-size=2G --file-num=3 prepare
for each in 1 4 8 16 32; do
  echo "--- FileIO Threads: $each ---"
  sysbench fileio --file-total-size=2G --file-test-mode=rndwr --max-time=30 --max-requests=0 --file-block-size=4K --file-num=3 --num-threads=$each run | grep -E "read/write requests/s:|written, MiB/s:|min:|avg:|max:"
done
sysbench fileio --file-total-size=2G --file-num=3 cleanup
'@ | ssh -i "$env:USERPROFILE\Downloads\labsuser.pem" ubuntu@54.165.219.79 "bash -s"
```

Observed sysbench output (2026-12-05):

```text
--- CPU Threads: 1 ---
    events per second:    37.81
    total time:                          10.0219s
    total number of events:              379
         min:                                   25.63
         avg:                                   26.44
         max:                                   27.77
         95th percentile:                       27.17
--- CPU Threads: 2 ---
    events per second:    37.83
         avg:                                   52.83
         95th percentile:                       57.87
--- CPU Threads: 4 ---
    events per second:    37.80
         avg:                                  105.54
         95th percentile:                      121.08
--- CPU Threads: 8 ---
    events per second:    37.79
         avg:                                  211.03
         95th percentile:                      235.74
--- CPU Threads: 16 ---
    events per second:    37.80
         avg:                                  420.29
         95th percentile:                      475.79
--- CPU Threads: 32 ---
    events per second:    37.79
         avg:                                  829.30
         95th percentile:                      943.16
--- CPU Threads: 64 ---
    events per second:    37.75
         avg:                                 1598.05
         95th percentile:                     1869.60

=== DISK STRESS TEST 2G ===
2147500032 bytes written in 15.03 seconds (136.25 MiB/sec).
--- FileIO Threads: 1 ---
    written, MiB/s:               5.94
         avg:                                    0.64
         max:                                    5.15
--- FileIO Threads: 4 ---
    written, MiB/s:               5.89
         avg:                                    2.57
         max:                                   38.97
--- FileIO Threads: 8 ---
    written, MiB/s:               5.68
         avg:                                    5.34
         max:                                   50.94
--- FileIO Threads: 16 ---
    written, MiB/s:               5.66
         avg:                                   10.70
         max:                                   62.54
--- FileIO Threads: 32 ---
    written, MiB/s:               5.67
         avg:                                   21.40
         max:                                  123.74
```

Looking at the cpu output, events per second stayed almost the same at around 37.75 to 37.83 from 1 thread all the way to 64 threads, while average latency doubled every time we doubled the threads (26.44 ms at 1 thread up to 1598.05 ms at 64 threads). Because t2.micro only has 1 virtual cpu, 1 thread already takes up the whole cpu, so adding more threads just makes them wait in a queue for their turn. For the disk test, making the 2.15 gb files in prepare wrote fast at 136.25 mib/sec, while the 4k random writes stayed slow around 5.66 to 5.94 mib/s and average latency went from 0.64 ms up to 21.40 ms as more threads fought over ebs iops.

Later on 2026-12-11, we ran simpler single commands to take terminal screenshots for the report. In the cpu screenshot (sysbench cpu --cpu-max-prime=200000 --threads=8 --time=60 run), we got 37.81 events/sec with 2,273 events in 60.11s and 211.46 ms average latency, which is almost identical to our 8-thread run on 2026-12-05. In the disk screenshot, sysbench fileio prepare wrote 2,147,500,032 bytes (2047 mb) in 15.03 seconds (136.23 mib/sec), but the run command got an error on test_file.3 because we forgot to include --file-num=3 on the run line, so sysbench tried to open 128 default files instead of 3.

![Sysbench CPU 8-Thread Stress Test (2026-12-11)](07_sysbench_cpu_8threads.png)

![Sysbench FileIO Prepare and Missing Flag Issue (2026-12-11)](08_sysbench_fileio_issue.png)

We also got the cloudwatch numbers from cli on 2026-12-05 for the public machine (cpu utilization, volume write ops, and volume write bytes):

```powershell
PS C:\Users\moner\cloudlab1> aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-057f0f217688116b0 --start-time $start --end-time $end --period 60 --statistics Average Maximum --query "sort_by(Datapoints,&Timestamp)[*].[Timestamp,Average,Maximum]" --output table
---------------------------------------------------------------------------
|                           GetMetricStatistics                           |
+---------------------------+----------------------+----------------------+
|  2026-12-05T16:50:00+01:00|  2.20069688734766    |  2.20069688734766    |
|  2026-12-05T16:51:00+01:00|  93.47166666666666   |  93.47166666666666   |
|  2026-12-05T16:52:00+01:00|  32.92833333333333   |  32.92833333333333   |
|  2026-12-05T16:53:00+01:00|  15.816666666666668  |  15.816666666666668  |
|  2026-12-05T16:54:00+01:00|  18.498784508308635  |  18.498784508308635  |
|  2026-12-05T16:55:00+01:00|  44.2367289813056    |  44.2367289813056    |
+---------------------------+----------------------+----------------------+

PS C:\Users\moner\cloudlab1> aws cloudwatch get-metric-statistics --namespace AWS/EBS --metric-name VolumeWriteOps --dimensions Name=VolumeId,Value=vol-0df9e6ab1660af795 --start-time $start --end-time $end --period 60 --statistics Sum --query "sort_by(Datapoints,&Timestamp)[*].[Timestamp,Sum]" --output table
------------------------------------------
|           GetMetricStatistics          |
+----------------------------+-----------+
|  2026-12-05T16:50:00+01:00 |  143.0    |
|  2026-12-05T16:51:00+01:00 |  13772.0  |
|  2026-12-05T16:52:00+01:00 |  92240.0  |
|  2026-12-05T16:53:00+01:00 |  90692.0  |
|  2026-12-05T16:54:00+01:00 |  50193.0  |
|  2026-12-05T16:55:00+01:00 |  414.0    |
+----------------------------+-----------+

PS C:\Users\moner\cloudlab1> aws cloudwatch get-metric-statistics --namespace AWS/EBS --metric-name VolumeWriteBytes --dimensions Name=VolumeId,Value=vol-0df9e6ab1660af795 --start-time $start --end-time $end --period 60 --statistics Sum --query "sort_by(Datapoints,&Timestamp)[*].[Timestamp,Sum]" --output table
-----------------------------------------------
|             GetMetricStatistics             |
+----------------------------+----------------+
|  2026-12-05T16:50:00+01:00 |  872448.0      |
|  2026-12-05T16:51:00+01:00 |  1753432064.0  |
|  2026-12-05T16:52:00+01:00 |  1000579072.0  |
|  2026-12-05T16:53:00+01:00 |  615624704.0   |
|  2026-12-05T16:54:00+01:00 |  339816448.0   |
|  2026-12-05T16:55:00+01:00 |  2613248.0     |
+----------------------------+----------------+
```

In these tables, cpu utilization went from 2.20% up to 93.47% at 16:51 when sysbench cpu ran. At the same time, volume write bytes reached 1,753,432,064 bytes (about 1.75 gb) during the fileio prepare step. Then at 16:52 and 16:53, volume write ops jumped to 92,240 and 90,692 ops/min for the 4k random writes while volume write bytes dropped down to 1.00 gb and 615.6 mb/min. The 44.24% cpu bump at 16:55 was from running apachebench in task 3.

The cloudwatch graphs exported on 2026-12-11 show the exact same behavior during the re-run: cpu utilization jumped to about 90% at 15:55 utc when sysbench cpu ran (and ~47% at 16:00 utc during apachebench), and volume write bytes went over 2.0 gb at 15:59 utc during fileio prepare.

![Public-Client CPUUtilization Graph (2026-12-11)](cw_public_cpu.png)

![Public-Client EBS Disk Graph (2026-12-11)](cw_public_ebs.png)

### Additional single threaded performance tests

In addition to the earlier benchmarks, we performed further CPU and disc I/O tests on the public EC2 instance. These tests made use of only a single thread and different parameters, which allowed us to observe the instances resource usage under smaller workloads and compare the results with the earlier multi-threaded tests. For the CPU tests we use the following command.

```powershell
sysbench cpu --cpu-max-prime=20000 --threads=1 --time=60 run
```

The test ran for 60 seconds using a single thread and a maximum prime number of 20000. We monitored CPU utilization in Cloudwatch before, during and also after the benchmark. The graph here shows a clear increase in CPU utilization during the tests, reaching approximately 17% before it returned to a low level.  This shows that the benchmark generated a measurable increase in CPU activity, while the instance returned towards its previous usage level after the tests were performed.

<p align="center">
  <img src="sysbench_cpu_before.png" width="32%">
  <img src="sysbench_cpu_during.png" width="32%">
  <img src="sysbench_cpu_after.png" width="32%">
</p>

For disc I/O tests, we used Sysbench to perform random read and write operations with 4KB blocks and a test file size of 1 GB. The test was configured to run for 120 seconds using one thread:

```powershell
sysbench fileio \
  --file-total-size=1G \
  --file-test-mode=rndrw \
  --file-block-size=4K \
  --time=120 \
  --threads=1 \
  prepare

sysbench fileio \
  --file-total-size=1G \
  --file-test-mode=rndrw \
  --file-block-size=4K \
  --time=120 \
  --threads=1 \
  run

sysbench fileio \
  --file-total-size=1G \
  --file-test-mode=rndrw \
  --file-block-size=4K \
  --time=120 \
  --threads=1 \
  cleanup
```

The initial Cloudwatch screenshot was taken after the Sysbench preparation command had been executed. It therefore does not represent a completely idle starting point, but still shows the preparation steps' metrics. During the actual random read write tests, the metrics showed further disc activity, before decreasing again after the benchmark was finished. After the benchmark was completed, the EBS metrics decreased towards their previous levels, which indicates that the additional disc activity was associated with the system workload.  

<p align="center">
  <img src="sysbench_fileio_after_prepare.png" width="32%">
  <img src="sysbench_fileio_during.png" width="32%">
  <img src="sysbench_fileio_after.png" width="32%">
</p>

Together, these additional tests give another example of how CPU utilization and EBS activity change in response to controlled workloads. They also complement the earlier benchmarks by showing the instance's behaviour during single threaded CPU and mixed random read write disc operations. 

### 2.3 Task 3 Load Generation, Results, and Meaning (WebServer and ApacheBench)

From the public machine, we first tested with curl that the web server (172.31.101.25) replied on http, and then ran ab -n 100000 -c 50 (100,000 requests from 50 users at the same time) so it ran long enough to show up clearly in cloudwatch's 1-minute graph.

```powershell
PS C:\Users\moner\cloudlab1> ssh -i "$env:USERPROFILE\Downloads\labsuser.pem" ubuntu@54.165.219.79 "curl -I http://172.31.101.25/index.html"
HTTP/1.1 200 OK
Date: Sat, 05 Dec 2026 15:54:39 GMT
Server: Apache/2.4.52 (Ubuntu)
Content-Length: 10671
Content-Type: text/html

PS C:\Users\moner\cloudlab1> ssh -i "$env:USERPROFILE\Downloads\labsuser.pem" ubuntu@54.165.219.79 "ab -n 100000 -c 50 http://172.31.101.25/index.html"
Benchmarking 172.31.101.25 (be patient)
Completed 10000 requests
...
Completed 100000 requests
Finished 100000 requests

Server Software:        Apache/2.4.52
Server Hostname:        172.31.101.25
Server Port:            80
Document Path:          /index.html
Document Length:        10671 bytes
Concurrency Level:      50
Time taken for tests:   31.007 seconds
Complete requests:      100000
Failed requests:        0
Total transferred:      1094500000 bytes
HTML transferred:       1067100000 bytes
Requests per second:    3225.11 [#/sec] (mean)
Time per request:       15.503 [ms] (mean)
Time per request:       0.310 [ms] (mean, across all concurrent requests)
Transfer rate:          34471.46 [Kbytes/sec] received
```

In the ab run on 2026-12-05, the web server finished all 100,000 requests in 31.007 seconds with 0 errors, doing 3,225.11 requests per second and an average of 15.503 ms per batch of 50 requests. Because each page was 10,671 bytes plus http headers, it sent 1,094,500,000 bytes (about 1.09 gb) at 34,471.46 kb/sec.

The screenshots taken later on 2026-12-11 show the same curl 200 ok reply and the ab re-run finishing 100,000 requests in 30.997 seconds (3,226.13 requests/sec, 0 failed requests, 15.498 ms mean per request, 34,482.43 kb/sec, and 169 ms for the slowest request).

![Curl Check and ApacheBench Progress (2026-12-11)](09_curl_and_ab_progress.png)

![ApacheBench Results Summary (2026-12-11)](10_ab_results_summary.png)

![ApacheBench Results Continuation 1 (2026-12-11)](10b_ab_results_scroll_1.png)

![ApacheBench Results Continuation 2 (2026-12-11)](10c_ab_results_scroll_2.png)

![ApacheBench Latency Percentiles 1 (2026-12-11)](10d_ab_percentiles_1.png)

![ApacheBench Latency Percentiles 2 (2026-12-11)](10e_ab_percentiles_2.png)

Next we pulled the cloudwatch numbers on 2026-12-05 for the web server (i-07e62e0bc7155c959):

```powershell
PS C:\Users\moner\cloudlab1> aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name NetworkOut --dimensions Name=InstanceId,Value=i-07e62e0bc7155c959 --start-time $start --end-time $end --period 60 --statistics Sum --query "sort_by(Datapoints,&Timestamp)[*].[Timestamp,Sum]" --output table
----------------------------------------------
|             GetMetricStatistics            |
+----------------------------+---------------+
|  2026-12-05T16:53:00+01:00 |  0.0          |
|  2026-12-05T16:54:00+01:00 |  34503987.0   |
|  2026-12-05T16:55:00+01:00 |  860973451.0  |
+----------------------------+---------------+

PS C:\Users\moner\cloudlab1> aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name NetworkPacketsOut --dimensions Name=InstanceId,Value=i-07e62e0bc7155c959 --start-time $start --end-time $end --period 60 --statistics Sum --query "sort_by(Datapoints,&Timestamp)[*].[Timestamp,Sum]" --output table
-------------------------------------------
|           GetMetricStatistics           |
+----------------------------+------------+
|  2026-12-05T16:50:00+01:00 |  205184.0  |
|  2026-12-05T16:55:00+01:00 |  723817.0  |
+----------------------------+------------+

PS C:\Users\moner\cloudlab1> aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-07e62e0bc7155c959 --start-time $start --end-time $end --period 60 --statistics Average Maximum --query "sort_by(Datapoints,&Timestamp)[*].[Timestamp,Average,Maximum]" --output table
---------------------------------------------------------------------------
|                           GetMetricStatistics                           |
+---------------------------+----------------------+----------------------+
|  2026-12-05T16:53:00+01:00|  1.45                |  1.45                |
|  2026-12-05T16:54:00+01:00|  1.4518874536897968  |  1.4518874536897968  |
|  2026-12-05T16:55:00+01:00|  47.98333333333333   |  47.98333333333333   |
+---------------------------+----------------------+----------------------+
```

In the web server tables, network out went from 0.0 when idle up to 860,973,451 bytes (around 861 mb) at 16:55, and network packets out hit 723,817 packets/min, which matches the 1.09 gb sent in the 31-second ab run. At the same time, web server cpu utilization went from 1.45% up to 47.98% to answer the 50 concurrent apache connections.

The cloudwatch dashboard screenshots and exported graphs taken on 2026-12-11 show the same spike at 16:00 utc, where network out reached about 1.135 gb, network packets out hit about 120k packets/min, and network packets in hit about 100k packets/min.

![CloudWatch Lab2-Dashboard Overview (2026-12-11)](11_cloudwatch_lab2_dashboard.png)

![CloudWatch Lab2-Dashboard Alternate View (2026-12-11)](11b_cloudwatch_lab2_dashboard_alt.png)

![WebServer NetworkIn and NetworkOut Graph (2026-12-11)](cw_webserver_net.png)

![WebServer Packets and CPU Graph (2026-12-11)](cw_webserver_packets_cpu.png)

### 2.4 Issues We Ran Into and How We Fixed Them

We ran into four problems during the lab. First, df -h / showed the default t2.micro root disk was only 7.6g with 5.6g free since ubuntu used 2.0g, so the 8g fileio command from the lab guide would have run out of space. We fixed this by changing --file-total-size to 2g and running cleanup after. Second, checking disk write ops and disk write bytes under ec2 metrics gave empty tables because t2.micro uses ebs disks, so we switched to ebs metrics with volume id vol-0df9e6ab1660af795 to see the disk numbers. Third, when we first piped a multi-line powershell script into ssh bash -s on 2026-12-05, windows line endings put a carriage return character at the end of /index.html, so apache sent back 100,000 404 errors (321 bytes each). Running ab -n 100000 -c 50 http://172.31.101.25/index.html directly inside the ssh command fixed it and gave 100,000 normal 200 ok replies. Fourth, during the 2026-12-11 re-run in the fileio screenshot, we forgot --file-num=3 on the run line, so sysbench looked for 128 default files and failed on test_file.3; adding --file-num=3 on prepare, run, and cleanup fixes this.

---

## 3. Cleanup and Cost Management

To not waste our 50 dollar aws academy credit, we checked the aws console costs and usage panel (showing 0.94 dollars used so far in december) and terminated both ec2 instances (i-057f0f217688116b0 and i-07e62e0bc7155c959, both going from running to shutting-down) and deregistered our custom ami (ami-01ff99866125f5798, returning true) on 2026-12-11:

```powershell
aws ec2 terminate-instances --instance-ids i-057f0f217688116b0 i-07e62e0bc7155c959
aws ec2 deregister-image --image-id ami-01ff99866125f5798
```

![AWS Console Costs and Usage (2026-12-11)](12_aws_console_cost_usage.png)

![Terminating EC2 Instances and Deregistering Lab2AMI (2026-12-11)](13_cleanup_terminate_and_deregister.png)
