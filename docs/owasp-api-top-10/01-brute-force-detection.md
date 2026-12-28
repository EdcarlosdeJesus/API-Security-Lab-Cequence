# LAB 05: Brute Force Detection

**OWASP API2:2023 | Broken Authentication**

## 1. Overview

This laboratory explores brute force detection
capabilities using Cequence Security.

The experiment focuses on authentication
expressions, custom security rules, API
request simulation, and security risk analysis.

## 2. Lab Objectives

- Configure authentication expressions.
- Create a custom brute force detection rule.
- Generate controlled API test traffic.
- Analyze API security risk indicators.
- Explore OWASP API2:2023 Broken Authentication.

## 3. Environment

| Component | Description |
|-----------|-------------|
| Security Platform | Cequence Security |
| API Client | Postman |
| Environment | Authorized Training API |
| Endpoint | POST /anything/bruteforce |
| Security Category | OWASP API2:2023 |
| Detection Method | Custom Security Rule |

## 4. Security Rule Configuration

### Evidence 01: Authentication Expressions

![Authentication Expressions](../../screenshots/owasp01-auth-expression.png)

Authentication expressions were configured
to classify successful and failed login events.

**Successful Login Expression:**

```text
input.statusCode == 200 && input.sessionid != null
```

**Failed Login Expression:**

```text
input.statusCode == 401 || input.statusCode == 403 || input.statusCode == 502
```

The expressions define conditions used
to classify authentication outcomes.

HTTP 502 is not inherently an authentication
failure and requires additional context.

### Evidence 02: Custom Detection Rule

![Custom Security Rule](../../screenshots/owasp01-custom-rule.png)

**Rule Name:**

`CR_Brute_Force_High_Velocity_Targeted_Account`

**Rule Expression:**

```text
input.get_aggregate_count("A10", 900, "USERNAME") >= 2
```

**Rule Weight:** 30

The custom rule uses an aggregate count
associated with the USERNAME identifier.

The precise aggregation semantics depend
on the configured Cequence context.

## 5. API Request Simulation

### Evidence 03: Postman Request

![Postman Request](../../screenshots/owasp01-postman-request.png)

A controlled POST request was submitted
to the training API using Postman.

**Endpoint:**

`POST /anything/bruteforce`

**Request Body:**

```json
{
  "username": "admin",
  "attempts": 12,
  "delay_ms": 100
}
```

**HTTP Response:** 200 OK

The payload represents a simulated
brute force testing scenario.

The attempts field does not independently
prove that multiple authentication requests
were executed.

## 6. Detection Results

### Evidence 04: Endpoint Security Overview

![Endpoint Risk](../../screenshots/owasp01-endpoint-risk.png)

Cequence displayed the following information:

- Authentication: No Auth
- Risk Score: 8
- Threat Type: Others
- Risk Category: OWASP API Top 10
- Mitigation: No action recorded

These findings demonstrate security risk
classification associated with the endpoint.

### Evidence 05: OWASP Risk Posture

![OWASP Risk Posture](../../screenshots/owasp01-risk-posture.png)

The Cequence Security Posture dashboard
displayed the Broken Authentication category.

**Observed Configuration:**

- Category: Broken Authentication
- Enabled Rules: 32/32

### Evidence 06: Brute Force Rule Detection

![Brute Force Rule Detection](../../screenshots/owasp01-bruteforce-rule-trigger.png)

Cequence Security recorded an event associated
with the custom brute force detection rule.

**Triggered Rule:**

`CR_Brute_Force_High_Velocity_Targeted_Account`

**Observed Event Details:**

- HTTP Method: POST
- Endpoint: /anything/bruteforce
- Username: admin
- HTTP Status Code: 200
- Mitigation Action: no-action

The event details listed the custom brute
force rule among the associated security rules.

This evidence confirms that the rule was
associated with the observed API transaction.

It does not independently establish the
number of actual failed authentication attempts.

### Evidence 07: Security Event Details

![Security Event Details](../../screenshots/owasp01-bruteforce-event-details.png)

The Cequence event details displayed
additional information about the monitored
API transaction.

**Security Observations:**

- Custom brute force rule listed in the event.
- Additional suspicious request indicators.
- HTTP POST request associated with the endpoint.
- No mitigation action recorded.

These findings demonstrate security event
visibility and rule-based classification
within Cequence Security.

## 7. Security Analysis

The laboratory demonstrated authentication
expression configuration and custom security
rule creation in Cequence Security.

The monitored endpoint was associated with
the OWASP API Top 10 risk category.

The observed risk score was 8.

The results document rule configuration,
controlled API testing, and security
risk classification.

## 8. Conclusion

This laboratory explored Cequence Security
capabilities related to authentication
monitoring and brute force risk assessment.

The experiment included:

1. Authentication expression configuration.
2. Custom security rule creation.
3. Controlled API request simulation.
4. Security posture analysis.
5. OWASP risk classification.

**Lab Status:** Configuration and Initial Risk Analysis Completed
