# EXPERIMENT 5
# AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL

## OBJECTIVE

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

---

## REQUIREMENTS

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

---

# PART A — ACCESS AWS CLOUDTRAIL

## STEP 1: LOGIN TO AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. In the AWS search bar, type CloudTrail.
4. Select AWS CloudTrail.

### Screenshot: AWS CloudTrail Dashboard

## STEP 2: OPEN EVENT HISTORY

1. In the CloudTrail navigation menu, select Event History.
2. CloudTrail displays recent AWS activity.
3. Review the available events.

The Event History page may display the following information:

- Event Time
- Username
- Event Name
- Event Source
- Resource Type
- Resource Name

**Screenshot 2: CloudTrail Event History**

---

# PART B — ANALYZE A CLOUDTRAIL EVENT

## STEP 3: SELECT AN EVENT

1. From the Event History list, select an S3-related event.
2. Click the event to open its details.
3. Examine the event information and the event record/JSON.

For this experiment, a `CreateBucket` event can be used.

## STEP 4: ANALYZE THE CREATEBUCKET EVENT

The `CreateBucket` event indicates that an Amazon S3 bucket creation operation occurred.

Record the following information:

| Parameter | Observation |
|---|---|
| Event Time | __________ |
| User Name | __________ |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | __________ |
| Read-only | __________ |
| Error Code | __________ |
| Activity | S3 Bucket Creation |

### MEANING OF IMPORTANT FIELDS

| Field | Meaning |
|---|---|
| Event Time | Time at which the activity occurred |
| User Name | User/identity associated with the activity |
| Event Name | AWS operation that was performed |
| Event Source | AWS service that generated the event |
| AWS Region | Region where the activity occurred |
| Read-only | Indicates whether the event was only a read operation or involved a change |
| Error Code | Indicates whether an error occurred |

**Screenshot 3: CreateBucket Event Details**

---

# PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT

## STEP 5: SELECT ANOTHER EVENT

1. Return to CloudTrail → Event History.
2. Select another event.
3. Open its details.
4. Record the important fields.

For example, an event such as `AutomatedDefaultVpcCreation` may be present.

This event is associated with Amazon EC2.

## STEP 6: ANALYZE THE SECOND EVENT

Record the following information:

| Parameter | Observation |
|---|---|
| Event Time | __________ |
| User Name | __________ |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | __________ |
| Read-only | __________ |
| Error Code | __________ |
| Activity | Automated Default VPC Creation |

**Screenshot 4: Second CloudTrail Event Details**

---

# PART D — COMPARE THE EVENTS

## STEP 7: PREPARE THE AUDIT COMPARISON

Compare the two CloudTrail events.

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | __________ | __________ |
| User Name | __________ | __________ |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | __________ | __________ |
| Read-only | __________ | __________ |
| Error Code | __________ | __________ |
| Activity | S3 Bucket Creation | Automated VPC Creation |
