# Investigating Accidental EC2 Instance Terminations using AWS CloudTrail

This guide provides a step-by-step process for identifying who terminated an Amazon EC2 instance and confirming the instance's details (like its "Name" tag), even if you don't know the instance ID beforehand. This process uses the **AWS CloudTrail Event History**, which is enabled by default on all AWS accounts.

## The Problem

An EC2 instance has been terminated, but the following information is unknown:

* Who performed the termination action.
* The specific instance ID (`i-xxxxxxxxxxxxxxxxx`) of the terminated machine.
* You might only remember the "Name" tag you gave the instance (e.g., "My-Web-Server").

## Solution Overview

We will use AWS CloudTrail to work backward. First, we'll find the record of the termination to get the instance ID. Then, we'll use that instance ID to find the record of the instance's creation, which contains the "Name" tag and other configuration details.

---

## Step-by-Step Investigation Guide

### Part 1: Find the Terminated Instance ID

The first step is to find the log entry for the termination itself.

1.  **Navigate to CloudTrail:**
    * Log in to your AWS Management Console.
    * In the search bar, type `CloudTrail` and navigate to the service dashboard.
    * On the left-hand menu, click on **Event history**.

2.  **Filter for Termination Events:**
    * In the "Lookup attributes" filter bar, select **Event name** from the dropdown.
    * In the text box that appears, type `TerminateInstances` and press Enter.
    * Optionally, you can also filter by a **time range** if you know approximately when the instance was deleted.

3.  **Identify the Instance ID:**
    * You will see a list of all `TerminateInstances` events. Click on an event to view its details.
    * In the event record (JSON format), look for the `requestParameters` section. Inside, you will find the `instanceId`.
    * Copy this `instanceId` (e.g., `i-0123456789abcdef0`). If multiple instances were terminated, you may need to check each one in the next part.

    ```json
    "requestParameters": {
        "instanceSet": {
            "items": [
                {
                    "instanceId": "i-0123456789abcdef0"
                }
            ]
        }
    },
    ```

### Part 2: Identify the Instance history 

Now that you have the instance ID, you can find the log for when it was first created.

1.  **Clear Previous Filters:** In the CloudTrail Event History, click "Clear filter".

2.  **Filter by Resource Name (Instance ID):**
    * In the "Lookup attributes" dropdown, select **Resource name**.
    * Paste the `instanceId` you copied from Part 1 into the text box and press Enter.
    * **Note:** In CloudTrail's filter, "Resource name" refers to the resource's unique identifier (like an instance ID), not its user-defined "Name" tag.


## Key Takeaways

* **CloudTrail is your audit log:** It records most API actions taken in your AWS account.
* **Event History is Free:** The last 90 days of management events are recorded by default at no cost.
* **"Resource name" vs. "Name" Tag:** When filtering in CloudTrail, `Resource name` refers to the unique ID (e.g., `i-xxxx`), not the human-readable `Name` tag.

## Best Practice: Configure a Trail

For security and compliance, it is highly recommended to create a **CloudTrail Trail**. A Trail saves your event logs to an S3 bucket for long-term retention beyond the default 90 days, ensuring you always have a complete audit history.
