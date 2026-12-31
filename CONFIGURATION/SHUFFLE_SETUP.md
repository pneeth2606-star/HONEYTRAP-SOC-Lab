# HONEYTRAP – Shuffle SOAR Configuration

## 1. Purpose

Shuffle was used as the SOAR platform in the HONEYTRAP lab.

The workflow receives alert information from Splunk through a webhook and sends email notifications containing the available incident details.

## 2. Workflow Information

| Setting | Configuration |
|---|---|
| Platform | Shuffle |
| Workflow name | HONEYTRAP - SOC Alert Response |
| Trigger | Webhook |
| Processing | Shuffle Tools datastore action |
| Notification | Email |
| Response type | Email notification |

## 3. Workflow Design

The workflow contains the following main steps:

1. Webhook trigger
2. Shuffle Tools – Set Datastore Value
3. Email application – Send email

## 4. Webhook Trigger

A webhook trigger was configured to receive alert information from Splunk.

The Splunk Cowrie alerts were connected to the Shuffle workflow.

The webhook receives alert information when the configured alert action runs.

## 5. Datastore Action

A Shuffle Tools datastore action was configured.

The datastore key used was:

`honeytrap_last_alert`

The received execution data was stored using the workflow execution data.

This step helped retain the received alert information during workflow execution.

## 6. Email Notification

An email action was configured to send security notifications.

The notification template included:

- Alert name
- Severity
- Source IP
- Target user information, where available
- Failed attempt information, where available
- Investigation instructions

The workflow used execution data from the webhook to populate the relevant alert fields.

## 7. Tested Alert Scenarios

Two Cowrie alert scenarios were tested.

### Scenario 1 – Failed SSH Login

The Splunk failed-login alert generated a HIGH severity notification.

The email contained the alert name, source IP and failed-login information.

### Scenario 2 – Reconnaissance Activity

The Splunk reconnaissance alert generated a MEDIUM severity notification.

The email contained the alert name and source IP, along with investigation instructions.

## 8. Validation

The following checks were completed:

- Webhook trigger received alert data.
- Datastore action executed.
- Email action executed.
- Failed SSH login notification was received.
- Reconnaissance notification was received.
- Workflow executions were reviewed.

## 9. Response Limitations

Shuffle was used for alert notification and basic workflow processing.

The workflow did not automatically:

- Block source IP addresses.
- Disable user accounts.
- Terminate endpoint processes.
- Isolate Windows endpoints.
- Perform automatic incident remediation.

The analyst is expected to review the notification and investigate the corresponding events.

## 10. SOC Workflow

The implemented notification process follows this sequence:

1. Splunk identifies matching suspicious activity.
2. A configured alert is triggered.
3. Alert information reaches the Shuffle webhook.
4. Shuffle processes the alert information.
5. An email notification is sent.
6. The SOC analyst reviews the alert and investigates further.