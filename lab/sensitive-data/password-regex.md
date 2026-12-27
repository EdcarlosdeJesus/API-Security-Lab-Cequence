# Password Detection - Cequence Security

## 1. Overview

This document describes the custom Sensitive Data
Expression (SDE) configured in Cequence Security
to identify password-related fields in API traffic.

## 2. Rule Configuration

| Parameter | Value |
|-----------|-------|
| Rule Name | Password_Detection |
| Region | Global |
| Status | Enabled |
| Regex Pattern | `.{8,}` |
| Keyword | password |
| Mask Data | Yes |
| Masking Method | Format Preserving Encryption |

## 3. Regular Expression

```regex
.{8,}
```

### Regex Explanation

The expression matches sequences containing
eight or more characters.

- `.` matches a character.
- `{8,}` requires at least eight repetitions.

The keyword `password` provides field context
for the detection rule.

The regular expression alone does not
determine whether a value is a real password.

## 4. Example Test Payload

```json
{
  "User": "Teste123",
  "password": "Senha123!"
}
```

The payload contains synthetic credentials
used exclusively for laboratory testing.

## 5. Detection Validation

During the experiment, Cequence Security
identified password-related data associated
with the monitored API endpoint.

Observed information:

- Endpoint: POST /anything/Password
- Sensitive Data: PASSWORD
- Response Field: json.password
- Detection Labels: PASSWORD, PWD

## 6. Security Analysis

The experiment demonstrates how a custom
Sensitive Data Expression can support
password-related field classification
in API traffic.

A successful detection does not necessarily
indicate a confirmed credential leak
or authentication vulnerability.

## 7. Conclusion

The Password_Detection rule demonstrates
the use of regular expressions and field
context to identify password-related data
in monitored API traffic.
