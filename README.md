## AWS-LOAD-BALANCER
AWS LOAD BALANCER

## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
## Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

## Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

## Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

## Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

## Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.

## Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT
<img width="1920" height="1080" alt="Screenshot (194)" src="https://github.com/user-attachments/assets/1f779657-e2c7-4f20-bd01-5dcb8b11a53a" />
<img width="1920" height="1080" alt="Screenshot (195)" src="https://github.com/user-attachments/assets/9bba1019-fc29-4ea9-b6f7-4dcc5c64dbf2" />
<img width="1920" height="1080" alt="Screenshot (196)" src="https://github.com/user-attachments/assets/7c7e18dc-141c-4ace-8f18-98f11ff612ba" />
<img width="1920" height="1080" alt="Screenshot (197)" src="https://github.com/user-attachments/assets/7e92ba19-ae08-4697-a04d-9434cbc3732f" />
<img width="1920" height="1080" alt="Screenshot (198)" src="https://github.com/user-attachments/assets/25acc793-e080-4fa9-ad2f-cf83cac2df0e" />
<img width="1920" height="1080" alt="Screenshot (199)" src="https://github.com/user-attachments/assets/5e3fb3e8-87db-4cef-82ab-0ce63737a7e5" />
<img width="1920" height="1080" alt="Screenshot (200)" src="https://github.com/user-attachments/assets/d254131e-c43f-4cc1-a38e-4f82b410cea5" />
<img width="1920" height="1080" alt="Screenshot (201)" src="https://github.com/user-attachments/assets/30491595-7b9f-48ae-b633-6c25bcd70368" />
<img width="1920" height="1080" alt="Screenshot (203)" src="https://github.com/user-attachments/assets/e67d9fda-3bdc-4fc1-a9fe-5d685d88660f" />
<img width="1920" height="1080" alt="Screenshot (204)" src="https://github.com/user-attachments/assets/d01bb1dc-f361-4392-bf9b-574fbe168626" />
<img width="1920" height="1080" alt="Screenshot (205)" src="https://github.com/user-attachments/assets/735803f4-75ae-4b45-b934-d0432512e603" />
<img width="1920" height="1080" alt="Screenshot (206)" src="https://github.com/user-attachments/assets/d50038a9-c16b-461e-80e8-dac4a861823e" />
<img width="1920" height="1080" alt="Screenshot (207)" src="https://github.com/user-attachments/assets/acc3517a-0cec-4b94-86fd-c17aabfc09e5" />
<img width="1920" height="1080" alt="Screenshot (208)" src="https://github.com/user-attachments/assets/951f3dfa-f7c5-484b-b63c-11ae4d18e4fa" />
<img width="1920" height="1080" alt="Screenshot (209)" src="https://github.com/user-attachments/assets/3b3113c6-a202-46b4-8e6d-6151ab882b0a" />
<img width="1920" height="1080" alt="Screenshot (210)" src="https://github.com/user-attachments/assets/b7fe68fe-6344-4092-a894-f9c547293743" />
<img width="1920" height="1080" alt="Screenshot (211)" src="https://github.com/user-attachments/assets/7a230d84-f0d5-45ff-9c0a-cd0f67e3c021" />
<img width="1920" height="1080" alt="Screenshot (213)" src="https://github.com/user-attachments/assets/0814a922-b1b2-440d-a994-fe69439db4f4" />
<img width="1920" height="1080" alt="Screenshot (215)" src="https://github.com/user-attachments/assets/6304fed5-3fc5-4fe3-991c-90ea97e8763e" />
<img width="1920" height="1080" alt="Screenshot (216)" src="https://github.com/user-attachments/assets/57a625f7-db55-41a5-9fc0-494882ef5ee5" />
<img width="1920" height="1080" alt="Screenshot (217)" src="https://github.com/user-attachments/assets/0df96f94-7861-4da7-b702-ef805377f030" />

## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
