# n8n-wazuh-ip-blocker-1q6od

## Overview

This n8n workflow receives security alerts from Wazuh via a webhook, extracts potential malicious IP addresses, enriches them with threat intelligence from VirusTotal, and then conditionally blocks them on a pfSense firewall. It uses an 'allow-list' approach based on country and provides detailed email notifications for both blocked and skipped IPs.

## Features

- Wazuh webhook listener for real-time alert processing
- Robust IP extraction from various nested JSON paths (srcip, dstip, agent_ip)
- IPv4 validation and port stripping for extracted IPs
- VirusTotal integration for IP reputation and country information
- Conditional blocking logic based on IP's country (e.g., skip local IPs)
- Dynamic management of pfSense firewall IP aliases (GET, PATCH)
- Prevents duplicate IP entries in pfSense aliases
- Instant application of pfSense firewall changes
- HTML-formatted email notifications for blocked and skipped actions
- Detailed alert summaries in notifications

## Services Used

- Wazuh
- VirusTotal
- pfSense Firewall
- Gmail
- Sophos Firewall (disabled)

## Trigger

The workflow is triggered by an incoming HTTP POST request to the 'Wazuh IP Alert Webhook' endpoint.

## Prerequisites

- An active n8n instance
- Wazuh setup configured to send alerts to the n8n webhook
- A VirusTotal API key
- pfSense firewall with API enabled and accessible from n8n
- A pre-existing pfSense firewall alias named 'maaztest' (case-sensitive) for blocking
- A configured Gmail account for sending notifications

## Credentials

- VirusTotal API Key (Type: VirusTotalApi)
- pfSense API Key (Type: Generic Credential for HTTP Request, requires X-API-Key header)
- Gmail OAuth2 Credential (Type: OAuth2)

## Configuration

1. Configure the 'Wazuh IP Alert Webhook' node path (e.g., 'wazuh_alert') and note the full webhook URL for Wazuh integration.
2. Set up a 'VirusTotal account' credential with your VirusTotal API Key.
3. Update 'GET maaztest Alias' and 'PATCH maaztest Alias' nodes with your pfSense firewall's IP address and API key.
4. Review and adjust the 'If' node (country check) condition if the blocking policy for 'PK' (Pakistan) needs to be changed.
5. Set up a 'Gmail account' OAuth2 credential.
6. Update 'Gmail Notification' and 'Gmail Notification1' nodes with desired recipient email addresses.
7. Note: The 'Filter Malicious IPs (>2 Vendors)' node currently allows all IPs if `malicious_count >= 0`. To filter by Vendor count, adjust `rightValue` in the condition (e.g., to '2').
8. Note: The 'HTML Alert Summary' node's dynamic fields like 'Rule ID', 'Interface', 'Protocol', and 'Applied' are not fully populated by the preceding 'Prepare Alert Summary' node and might display static or empty values. The 'Prepare Alert Summary' node would need to be enhanced to provide these details if dynamic population is desired.
9. Optional: If using Sophos blocking, enable the 'Sophos Block IP' node and configure its URL, authentication, and request body accordingly. Also, enable and configure 'Merge Firewall Responses'.

## Usage

1. Ensure the n8n workflow is active.
2. Configure Wazuh to send JSON alerts to the 'Wazuh IP Alert Webhook' URL (POST method).
3. Upon receiving an alert, the workflow will extract IPs, check VirusTotal, and decide whether to block based on country.
4. If an IP is to be blocked, it will be added to the 'maaztest' alias on pfSense.
5. Email notifications will be sent to specified recipients, detailing the action taken or skipped.

## Troubleshooting

- **No IP address found error**: Ensure Wazuh alerts contain 'srcip', 'dstip', or 'agent.ip' in the expected nested paths.
- **Invalid IPv4 address format error**: Check the raw Wazuh alert data for the IP format; ensure it's a valid IPv4 address and modify the 'Extract Malicious IP' node's `stripPort` function if needed for unusual formats.
- **VirusTotal API errors**: Verify the API key, check VirusTotal service status, or consider rate limits.
- **pfSense alias not found error**: Confirm that an alias named 'maaztest' exists on your pfSense firewall and that its API is enabled and accessible.
- **pfSense API connectivity/authentication issues**: Verify pfSense IP, port, API key, and ensure n8n can reach the pfSense API endpoint (e.g., firewall rules, network connectivity). Check `allowUnauthorizedCerts` if using self-signed certs.
- **Gmail notification not received**: Check Gmail credential validity, recipient email addresses, and spam folders.
- **Incorrect HTML email content**: Verify the data passed to the 'HTML Alert Summary' nodes and cross-reference with the expected fields in the HTML templates.

## Security Notes

- The pfSense API is accessed using `allowUnauthorizedCerts: true`, which disables SSL certificate validation. This is a security risk and should only be used in trusted, controlled environments or if robust certificate management is not feasible. Ideally, a trusted certificate should be configured.
- pfSense API key is hardcoded in the `httpRequest` nodes. Consider using n8n's 'Secure Credential' feature for better management and separation.
- The workflow directly manipulates firewall rules. Ensure robust testing and understanding of its impact before deploying in production.
- Hardcoded email addresses should be managed carefully, especially in production environments, potentially using environment variables or expressions.
- The Sophos blocking node is disabled; if enabled, its security implications (API access, certificate handling) would also need review.
