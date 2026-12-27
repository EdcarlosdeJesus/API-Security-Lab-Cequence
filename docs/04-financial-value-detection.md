# LAB 04: Financial Value Sensitive Data Detection

## 1. Overview

This laboratory demonstrates how Cequence Security
can identify and classify financial value fields
within monitored API traffic.

The experiment focuses on configuring a custom
Sensitive Data Expression (SDE), generating
controlled API traffic using Postman, and
validating the detection results.

## 2. Lab Objectives

- Configure a custom financial value detection rule.
- Generate controlled API traffic using Postman.
- Identify financial value fields in API traffic.
- Validate sensitive data classification.
- Analyze the detection results in Cequence Security.

## 3. Environment

| Component | Description |
|-----------|-------------|
| Security Platform | Cequence Security |
| API Client | Postman |
| API Environment | Controlled Training API |
| HTTP Method | POST |
| Endpoint | /anything/Value |
| Data Format | JSON |
| Detection Method | Sensitive Data Expressions (SDE) |

## 4. Security Rule Configuration

### Evidence 01: Financial Value Detection Rule

![Financial Value Rule](../screenshots/lab04-01-financial-rule.png)

A custom Sensitive Data Expression named
Financial_Value was configured in Cequence Security.

### Rule Configuration

- Rule Name: Financial_Value
- Region: Global
- Status: Enabled
- Regex Pattern: `\d+\.\d{2}`
- Keywords: valor, valores, Value
- Mask Data: Enabled
- Masking Method: Format Preserving Encryption

### Regex Analysis

The regular expression identifies numeric
sequences containing a decimal point followed
by two decimal digits.

Example:

`1500.50`

The configured keywords provide context
for identifying financial value fields.

The expression does not independently
validate whether a matched number represents
a financial transaction.

## 5. API Request Simulation

### Evidence 02: Postman API Request

![Postman Request](../screenshots/lab04-02-postman-request.png)

A controlled HTTP POST request was sent
to the training API using Postman.

### Request Details

- Method: POST
- Endpoint: /anything/Value
- Content-Type: application/json
- HTTP Response: 200 OK

### Test Payload

The JSON payload included:

- Financial value
- Test customer name
- Synthetic tax identifier
- Date of birth
- Email address
- Phone number
- Address information
- Payment details

The financial value used during testing was:

`1500.50`

### Test Execution

Postman submitted the JSON payload to
the monitored API endpoint.

The API returned HTTP 200 OK.

This request generated controlled traffic
for analysis by Cequence Security.

## 6. Detection Results

### Evidence 03: Sensitive Data Classification

![Financial Detection](../screenshots/lab04-03-financial-detection.png)

Cequence Security classified the monitored
endpoint as processing financial-related data.

### Observed Results

- Endpoint: POST /anything/Value
- Sensitive Data: FINANCIA
- Authentication: No Auth
- Risk Score: 0
- Threat Types: None detected

The endpoint inventory displayed the
FINANCIA classification under Sensitive Data.

### Evidence 04: Response Data Analysis

![Response Detection](../screenshots/lab04-04-response-detection.png)

The Cequence Response tab displayed
the following field:

`json.value`

### Detection Information

- Field: json.value
- Sensitive Data Labels: FINANCIA, VALUE

The result demonstrates that Cequence
classified the financial value field
within the observed API response structure.

## 7. Security Analysis

The laboratory demonstrated the configuration
and validation of a custom Sensitive Data
Expression in Cequence Security.

The platform classified financial-related
data associated with the monitored endpoint.

The Response tab identified the json.value
field using the configured detection context.

The endpoint was labeled "No Auth" and
displayed a risk score of zero.

These es sensitive data
identification and classification rather
than confirmed financial data exposure.

## 8. Conclusion

This laboratory demonstrated how Cequence
Security can support financial value
detection in API environments.

The experiment included:

1. Custom Sensitive Data Expression configuration.
2. Controlled API request generation using Postman.
3. Sensitive data detection validation.
4. API response field classification.

The results highlight the importance of
API traffic visibility and sensitive data
classification in defensive security monitoring.

## Lab Status

Completed: Initial Financial Value Detection Validation
