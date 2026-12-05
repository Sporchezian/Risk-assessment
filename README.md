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
<img width="1522" height="731" alt="image" src="https://github.com/user-attachments/assets/b9c7349d-af01-4603-8a10-820c5a621064" />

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

### Screenshot: CloudTrail Event History
<img width="1520" height="861" alt="image" src="https://github.com/user-attachments/assets/1e44f923-ead2-477d-b7ef-134a6efaaab6" />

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
| Event Time | December 05, 2026, 09:21:19 (UTC+05:30) |
| User Name | root |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | us-east-1 |
| Read-only | false |
| Error Code | - |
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

### Screenshot: CreateBucket Event Details
<img width="1520" height="862" alt="image" src="https://github.com/user-attachments/assets/b5fadfc5-05da-4671-99ad-0069618d6264" />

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
| Event Time | December 05, 2026, 09:18:31 (UTC+05:30) |
| User Name | - |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | us-east-1 |
| Read-only | false |
| Error Code | - |
| Activity | Automated Default VPC Creation |

### Screenshot: Second CloudTrail Event Details
<img width="1521" height="862" alt="image" src="https://github.com/user-attachments/assets/f7cbefdd-b717-48fa-a6ce-96237da66fe5" />

---

# PART D — COMPARE THE EVENTS

## STEP 7: PREPARE THE AUDIT COMPARISON

Compare the two CloudTrail events.

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | December 05, 2026, 09:21:19 (UTC+05:30) | December 05, 2026, 09:18:31 (UTC+05:30) |
| User Name | root | - |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | us-east-1 | us-east-1 |
| Read-only | false | false |
| Error Code | - | - |
| Activity | S3 Bucket Creation | Automated VPC Creation |

# PART E — SECURITY AUDIT ANALYSIS

## STEP 8: IDENTIFY WHO, WHAT, WHEN AND WHERE

For each event, identify the following information:

**WHO?**

Who or which identity performed/generated the activity?

**WHAT?**

What AWS operation was performed?

**WHEN?**

At what date and time did the activity occur?

**WHERE?**

In which AWS Region did the activity take place?

**RESULT?**

Was the operation successful or did it generate an error?

## STEP 9: PREPARE THE FINAL AUDIT TABLE

Prepare the final audit table using the actual observations.

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| December 05, 2026, 09:21:19 (UTC+05:30) | root | CreateBucket | Amazon S3 | us-east-1 | false | successful | S3 Bucket Creation |
| December 05, 2026, 09:18:31 (UTC+05:30) | - | AutomatedDefaultVpcCreation | Amazon EC2 | us-east-1 | false | successful | Automated VPC Creation |

---

# RESULT

The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status. The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
