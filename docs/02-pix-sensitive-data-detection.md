# LAB 02: PIX Key Sensitive Data Detection

## 1. Overview

This laboratory demonstrates the detection and
classification of PIX key data in API traffic
using Cequence Security.

The analysis focuses on Sensitive Data Expressions
(SDE), API discovery, and security monitoring.

## 2. Lab Environment

- Security Platform: Cequence Security
- API Client: Postman
- HTTP Method: POST
- Endpoint: /anything/pix
- Data Format: JSON
- Security Focus: Sensitive Data Detection

## 3. Objectives

- Identify PIX key data in API requests.
- Analyze Sensitive Data Expressions.
- Examine sensitive data classification.
- Review API endpoint security information.
- Document findings and security recommendations.

## 4. Sensitive Data Expression Configuration

A custom Sensitive Data Expression named
PIX_Key_Detection was configured in Cequence.

Observed configuration:

- Expression Name: PIX_Key_Detection
- Region: Global
- Status: Enabled
- Data Masking: Enabled
- Masking Method: Format Preserving Encryption

The expression was designed to identify
PIX key patterns in API traffic.

## 5. Security Findings

Cequence identified sensitive data associated
with PIX keys in the monitored API endpoint.

### Observed Results

- Endpoint: POST /anything/pix
- Sensitive Data Classification: PIXKEYDE
- Authentication: No Auth
- Observed Traffic: 20
- Threat Types: None detected

The request analysis identified the
chavePix field with a frequency of 64%.

These observations demonstrate sensitive
data classification within the API inventory.

No confirmed data exposure vulnerability
was established by these screenshots.

## 6. Evidence

### Evidence 01: PIX Key Detection

![PIX Key Detection](../screenshots/05-pix-api-detection.png)

Cequence identified the chavePix field
as containing sensitive data.

### Evidence 02: Sensitive Data Expression

![PIX SDE Configuration](../screenshots/06-pix-sensitive-data-expression.png)

The PIX_Key_Detection expression was enabled
to identify PIX key patterns.

### Evidence 03: API Endpoint Overview

![PIX Endpoint Summary](../screenshots/07-pix-endpoint-summary.png)

The endpoint inventory displayed sensitive
data classification and security information.

### Evidence 04: Postman Request

![Postman PIX Request](../screenshots/08-pix-postman-request.png)

A controlled POST request was sent using
Postman with synthetic PIX-related test data.

The API returned HTTP 200 OK.

## 7. Security Analysis

The laboratory demonstrated how Cequence
can identify PIX-related data in API traffic.

The observed endpoint was labeled No Auth.

However, this observation alone does not
confirm an authentication vulnerability.

Further validation would be required
to determine whether sensitive information
is improperly exposed.

## 8. Security Recommendations

- Review authentication requirements.
- Validate authorization controls.
- Minimize unnecessary sensitive data exposure.
- Apply appropriate data masking.
- Monitor endpoints processing financial data.
- Investigate relevant security posture findings.

## 9. Conclusion

This laboratory demonstrated the use of
Cequence Security for identifying and
classifying PIX-related sensitive data.

The results highlight the importance of
API visibility, sensitive data monitoring,
and security risk assessment.

## Lab Status

Completed: Initial Detection Analysis
