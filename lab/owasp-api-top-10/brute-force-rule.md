# Brute Force Detection - Cequence Security

## 1. Overview

This document describes the authentication
expressions and custom security rule used
during the Brute Force Detection laboratory.

The experiment focuses on authentication
monitoring and security event classification.

## 2. Lab Environment

| Component | Description |
|-----------|-------------|
| Security Platform | Cequence Security |
| API Client | Postman |
| HTTP Method | POST |
| Endpoint | /anything/bruteforce |
| Security Reference | OWASP API2:2023 |
| Testing Environment | Authorized Training API |

## 3. Authentication Expressions

### Domain Configuration

**Host:**

`edge.datacequencelab.dpdns.org`

**URI Pattern:**

`/anything/*`

### Successful Login Expression

```text
input.statusCode == 200 && input.sessionid != null
```

This expression classifies a login as successful
when the response status is 200 and a session
identifier is present.

### Failed Login Expression

```text
input.statusCode == 401 || input.statusCode == 403 || input.statusCode == 502
```

This expression classifies the configured
HTTP status codes as failed login events.

HTTP 502 is not inherently an authentication
failure and requires additional context.

## 4. Custom Security Rule

### Rule Name

`CR_Brute_Force_High_Velocity_Targeted_Account`

### Rule Expression

```text
input.get_aggregate_count("A10", 900, "USERNAME") >= 2
```

### Rule Configuration

- Rule Weight: 30
- Static Rule: Disabled
- Detection Type: Aggregate-based custom rule

The rule evaluates an aggregate count
associated with the USERNAME identifier.

The precise meaning of the aggregation
parameters depends on the configured
Cequence context.

## 5. Test Payload

```json
{
  "username": "admin",
  "attempts": 12,
  "delay_ms": 100
}
```

The payload represents a controlled
brute force testing scenario.

The presence of the attempts field
does not independently confirm that
multiple authentication attempts occurred.

## 6. Detection Validation

Cequence Security recorded an API event
associated with the custom rule:

`CR_Brute_Force_High_Velocity_Targeted_Account`

### Observed Event Information

- HTTP Method: POST
- Endpoint: /anything/bruteforce
- Username: admin
- HTTP Status: 200
- Mitigation Action: no-action

The custom rule appeared in the event's
associated security rules.

This confirms rule association with
the observed event.

## 7. Security Analysis

The experiment demonstrated the configuration
of authentication expressions and a custom
aggregate-based security rule.

Cequence displayed the custom rule
within the observed API event details.

The available evidence does not independently
establish the number of actual failed login
attempts or confirm account compromise.

## 8. Conclusion

This laboratory demonstrated practical
experience with authentication monitoring,
custom rule configuration, and security
event investigation using Cequence Security.

The experiment supports defensive security
analysis related to OWASP API2:2023
Broken Authentication.
