# LAB 03: Password Sensitive Data Detection

## 1. Overview

This laboratory demonstrates how Cequence Security
identifies password-related sensitive data in API traffic.

The experiment focuses on configuring a custom
Sensitive Data Expression (SDE), generating controlled
API traffic using Postman, and validating the
detection results in the Cequence platform.

## 2. Lab Objectives

- Configure a custom password detection rule.
- Generate controlled API traffic using Postman.
- Identify password-related fields in API traffic.
- Validate sensitive data classification.
- Analyze the detection results in Cequence Security.

## 3. Environment

| Component | Description |
|-----------|-------------|
| Security Platform | Cequence Security |
| API Client | Postman |
| API Environment | Controlled Training API |
| HTTP Method | POST |
| Endpoint | /anything/Password |
| Data Format | JSON |
| Detection Method | Sensitive Data Expressions (SDE) |

## 4. Security Rule Configuration

### Evidence 01: Password Detection Rule

![Password Detection Rule](../screenshots/lab03-01-password-rule.png)

A custom Sensitive Data Expression was configured
in Cequence Security to identify password-related
data in monitored API traffic.

### Rule Configuration

- Rule Name: Password_Detection
- Region: Global
- Status: Enabled
- Regex Pattern: `.{8,}`
- Keyword: password
- Mask Data: Enabled
- Masking Method: Format Preserving Encryption

### Regex Analysis

The regular expression matches sequences
containing eight or more characters.

The keyword "password" provides additional
context for identifying password-related fields.

The expression alone does not validate whether
a value is an actual password.

## 5. API Request Simulation

### Evidence 02: Postman API Request

![Postman Request](../screenshots/lab03-02-postman-request.png)

A controlled HTTP POST request was sent to
the training API using Postman.

### Request Details

- Method: POST
- Endpoint: /anything/Password
- Content-Type: application/json
- HTTP Response: 200 OK

### Test Payload

The request contained a test username
and a password-formatted value.

The test was performed in an authorized
laboratory environment using training data.

### Test Execution

Postman successfully submitted the JSON
payload to the monitored API endpoint.

The API returned HTTP 200 OK.

This request generated traffic for analysis
by Cequence Security.

## 6. Detection Results

### Evidence 03: Sensitive Data Classification

![Password Detection](../screenshots/lab03-03-password-detection.png)

Cequence Security identified the monitored
endpoint as processing password-related data.

### Observed Results

- Endpoint: POST /anything/Password
- Sensitive Data: PASSWORD
- Authentication: No Auth
- Risk Score: 0
- Threat Types: None detected

The endpoint inventory displayed the PASSWORD
classification under Sensitive Data.

### Evidence 04: Response Data Analysis

![Response Detection](../screenshots/lab03-04-response-detection.png)

The Cequence Response tab displayed the
following field:

`json.password`

### Detection Information

- Field: json.password
- Sensitive Data Labels: PASSWORD, PWD
- Observed Frequency: 100%

The result demonstrates that Cequence
classified the password-related field
within the observed API response structure.

## 7. Security Analysis

The laboratory demonstrated the configuration
and validation of a custom Sensitive Data
Expression in Cequence Security.

The platform classified password-related
data associated with the monitored endpoint.

The Response tab also identified the
json.password field as sensitive.

The endpoint was labeled "No Auth" and
displayed a risk score of zero.

These observations do not independently
confirm a security vulnerability.

The evidence demonstrates sensitive data
identification and classification rather
than confirmed credential exposure.

## 8. Conclusion

This laboratory demonstrated how Cequence
Security can support password-related
sensitive data detection in API environments.

The experiment included:

1. Custom Sensitive Data Expression configuration.
2. Controlled API request generation using Postman.
3. Sensitive data detection validation.
4. API response field classification.

The results highlight the role of API traffic
visibility and sensitive data classification
in defensive security monitoring.

## Lab Status

Completed: Initial Password Detection Validation
