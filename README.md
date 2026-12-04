# Active Directory Project 2.0
A hands-on enterprise security lab demonstrating how Windows domain activity can be monitored, unusual login behaviour identified, and security alerts brought to the attention of an analyst for review.

## Project Architecture

The diagram below shows the cloud-hosted Windows domain lab, Splunk monitoring server and Shuffle SOAR notification workflow. The SOC analyst receives an email with Approve and Reject options; the workflow waits for the analyst's decision.

![Active Directory security monitoring and SOAR notification architecture](assets/architecture.png)

## Objective

Built a cloud-hosted Active Directory lab and integrated it with Splunk Enterprise and Shuffle Cloud SOAR to monitor Windows authentication activity and route matching events through a notification and analyst-review workflow. Windows Security events were forwarded to Splunk, where a scheduled search identified successful logons matching the configured conditions. Matching alerts were sent to Shuffle, which posted notifications to Slack and emailed a SOC analyst with Approve/Reject links.

The verified workflow ends at the human-approval stage, where Shuffle pauses in a `WAITING` state. Automated Active Directory account disablement and post-remediation confirmation were not implemented or validated in this project.

## Skills Demonstrated

- Active Directory Domain Services deployment and Windows domain joining.
- Windows Security event collection using Splunk Universal Forwarder.
- Splunk search, scheduled alerts and webhook integration.
- Authentication-event investigation using Windows Event ID 4624 and logon-type context.
- Shuffle SOAR workflow configuration and webhook-driven automation.
- Slack Incoming Webhook integration and security notifications.
- Human-in-the-loop incident response using SOC analyst email approval.
- End-to-end workflow testing and validation.

## Tools & Technologies

<p align="left">
  <img src="https://img.shields.io/badge/Active_Directory-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Active Directory" />
  <img src="https://img.shields.io/badge/Windows_Server_2022-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server 2022" />
  <img src="https://img.shields.io/badge/Splunk_Enterprise-000000?style=for-the-badge&logo=splunk&logoColor=white" alt="Splunk Enterprise" />
  <img src="https://img.shields.io/badge/Splunk_Universal_Forwarder-000000?style=for-the-badge&logo=splunk&logoColor=white" alt="Splunk Universal Forwarder" />
  <img src="https://img.shields.io/badge/Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu Server" />
  <img src="https://img.shields.io/badge/Shuffle_SOAR-5B4BDB?style=for-the-badge&logoColor=white" alt="Shuffle SOAR" />
  <img src="https://img.shields.io/badge/Slack_Incoming_Webhooks-4A154B?style=for-the-badge&logo=slack&logoColor=white" alt="Slack" />
  <img src="https://img.shields.io/badge/Vultr_Cloud-007BFC?style=for-the-badge&logo=vultr&logoColor=white" alt="Vultr Cloud" />
</p>

## Workflow Overview

1. Windows domain controller and domain-joined test server generate Security event telemetry.
2. Splunk Universal Forwarder sends Windows events to Splunk Enterprise.
3. A scheduled Splunk search evaluates successful logon events (Event ID 4624) against the configured logon-type and source-address conditions.
4. Matching alert data is sent to a Shuffle Cloud workflow through a webhook.
5. Shuffle posts a notification to the Slack security channel and emails the SOC analyst with Approve/Reject links.
6. The workflow waits for the analyst's decision.

## Detailed Documentation

The full project report contains the lab architecture, infrastructure configuration, Active Directory setup, Splunk event collection and detection, Shuffle workflow, Slack integration, analyst email approval, validation results and implementation limitations.

**[View the Complete Project Report (PDF)](docs/MyDFIR_Active_Directory_Project_2_0_Report.pdf)**
