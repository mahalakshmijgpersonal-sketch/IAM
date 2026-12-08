# EXPERIMENT NO. 6 – LOGIN INTO AWS AND IMPLEMENT IDENTITY MANAGEMENT USING AMAZON IAM
## Name : Mahalakshmi J
## Register number: 212225230162
## AIM
To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

## REQUIREMENTS
AWS Account
Internet Connection
Web Browser
Amazon S3 Bucket
## PART A – ACCESS AWS IAM
### Step 1: Login to AWS Management Console
Open a web browser.
Go to the AWS Management Console.
Sign in using your AWS account credentials.
Search for IAM using the AWS search bar.
Select IAM (Identity and Access Management).

Screenshot 1 – AWS IAM Dashboard

<img width="1700" height="862" alt="image" src="https://github.com/user-attachments/assets/0303a8be-1644-4636-8e2b-7ce1f5712084" />


## PART B – CREATE AN IAM GROUP
### Step 2: Create an IAM Group
In the IAM dashboard, select User groups from the left menu.

Click Create group.

Enter the group name:

cloudSecurity_2026

Do not add users at this stage.

Click Create group.

The IAM group cloudSecurity_2026 is created.

Screenshot 2 – IAM Group Creation

<img width="1682" height="830" alt="image" src="https://github.com/user-attachments/assets/90c674f1-274f-46cf-9546-3e5f5f742d24" />

## Step 3: Attach an IAM Policy to the Group

Open the cloudSecurity_2026 group.

Select the Permissions tab.

Click Add permissions.

Select Attach policies directly.

Search for:

AmazonS3ReadOnlyAccess

Select the checkbox next to the policy.

Click Next and then Add permissions.

The group is now assigned read-only access to Amazon S3.

Screenshot 3 – Attached IAM Policy

<img width="1612" height="700" alt="image" src="https://github.com/user-attachments/assets/9fe604b7-d5bf-4dcb-a205-4e254d256dd8" />

## PART C – CREATE AN IAM USER
Step 4: Create an IAM User
From the IAM menu, select Users.

Click Create user.

Enter the username:

student-158

Click Next.

Screenshot 4 – IAM User Creation

<img width="1047" height="400" alt="image" src="https://github.com/user-attachments/assets/f29daae6-e499-4425-afc6-a57c4e38fc4b" />

### Step 5: Add the User to the IAM Group
On the Permissions page, select Add user to group.

Select the group:

cloudSecurity_2026

Click Next.

Review the details.

Click Create user.

The user student-158 is now a member of the cloudSecurity_2026 group.

Screenshot 5 – User Added to Group

<img width="1042" height="490" alt="image" src="https://github.com/user-attachments/assets/2d865752-af7c-47e1-9324-e6197ab45938" />

## PART D – VERIFY IAM PERMISSIONS
### Step 6: Verify User Permissions
Open IAM → Users.

Click student-158.

Open the Permissions tab.

Check whether the following policy is displayed:

AmazonS3ReadOnlyAccess

Check the Attached via column.

Verify that the policy is attached through the group cloudSecurity_2026.

The permission structure is:

student-158
     |
     v
cloudSecurity_2026
     |
     v
AmazonS3ReadOnlyAccess
     |
     v
Amazon S3 Read-only Access

Screenshot 6 – User Permissions Verification

<img width="1051" height="512" alt="image" src="https://github.com/user-attachments/assets/d0d389ca-c3ac-48be-a86e-eb5af77f9c54" />

### Step 7: Enable Console Access
Open IAM → Users → student-158.
Select Security credentials.
Find AWS Management Console access.
Enable console access if it is disabled.
Create or reset the console password if required.
Complete the configuration.
Console access should show Enabled.

Note: Keep the password safe and do not share it with others.

Screenshot 7 – Console Access Configuration

<img width="1052" height="557" alt="image" src="https://github.com/user-attachments/assets/e4f97290-4d92-47e2-859f-aa14f7fe7918" />

### Step 8: Obtain the AWS Account ID
Open the AWS Management Console.
Click the account name in the top-right corner.
Find the AWS Account ID.
Copy the 12-digit account ID.
Use your own AWS account ID for this experiment.

Screenshot 8 – AWS Account ID

<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/34752bd9-d173-41e1-b82f-d55bc01fe785" />

### Step 9: Login as the IAM User
Open a new browser window or Incognito window.

Visit the AWS Sign-in Page.

Select IAM user login.

Enter your AWS Account ID.

Enter the IAM username:

student-158

Enter the configured password.

Click Sign in.

Complete the password change if prompted.

The AWS Management Console should open under the IAM user student-158.

Screenshot 9 – IAM User Login
<img width="1045" height="517" alt="image" src="https://github.com/user-attachments/assets/f7aa6386-d477-47d1-9542-99e4da85265c" />

### Step 10: Verify Amazon S3 Access
After logging in as student-158, search for S3.
Open Amazon S3.
Select General purpose buckets.
Check whether the previously created S3 bucket is visible.
Open the bucket.
Check whether you can view the bucket and its objects.
This confirms that the IAM policy provides S3 read access.

Screenshot 10 – S3 Bucket Access

<img width="1041" height="521" alt="image" src="https://github.com/user-attachments/assets/28a5d08c-0210-4124-9aa7-d5cdeef963e8" />


### Step 11: Verify Least-Privilege Access
The user student-158 has been assigned the policy:

AmazonS3ReadOnlyAccess

Therefore, the user can view S3 data but cannot upload, modify, or delete objects through this policy.

For testing:

Open the S3 bucket as student-158.
Check the available operations.
Do not delete any existing objects.
If testing an upload, use a harmless test file.
Attempt the upload.
Check whether AWS displays an Access Denied message.
Important: The S3 console may display an Upload button even when the user does not have permission. The actual permission check happens when AWS attempts the upload.

Screenshot 11 – Access Denied Verification

<img width="1043" height="437" alt="image" src="https://github.com/user-attachments/assets/e8ec6ea8-4120-484a-84e4-8d8ea1e0f385" />

ART G – PERMISSION VERIFICATION TABLE
Parameter	Configuration
IAM Group	cloudSecurity_2026
IAM User	student-01
Attached Policy	AmazonS3ReadOnlyAccess
Policy Attachment	Through IAM Group
Console Access	Enabled
S3 Read Access	Allowed
S3 Upload Access	Denied
S3 Delete Access	Denied
RESULT
Thus, Identity and Access Management (IAM) was implemented in AWS by creating an IAM group, assigning the AmazonS3ReadOnlyAccess policy, creating an IAM user, enabling console access, and adding the user to the group.

The user's permissions were checked through the IAM Permissions page. The experiment demonstrates how AWS IAM provides user management, group-based permissions, and read-only access control for Amazon S3.

