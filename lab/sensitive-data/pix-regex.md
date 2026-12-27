# PIX Key Detection - Cequence Security

## 1. Overview

This document describes the custom Sensitive Data
Expression (SDE) configured in Cequence Security
to identify PIX key patterns in monitored API traffic.

The laboratory focuses on sensitive data detection
and classification in a controlled environment.

## 2. Rule Configuration

| Parameter | Value |
|-----------|-------|
| Rule Name | PIX_Key_Detection |
| Region | Global |
| Status | Enabled |
| Detection Method | Regular Expression |
| Mask Data | Enabled |
| Masking Method | Format Preserving Encryption |
| Sources | All |

## 3. Detection Patterns

The rule was designed to identify PIX key formats
and related field names.

The configured expression includes patterns
associated with:

- CPF-formatted keys
- CNPJ-formatted keys
- Email-formatted keys
- Random PIX keys

The configuration also uses field-related
keywords such as:

- pixkey
- chavePix
- chave-pix

## 4. Example Test Payload

```json
{
  "destinatario": "Test User",
  "pixkey": "test@example.com",
  "valor": 1291
}
```

All values are synthetic and intended
for authorized laboratory testing.

## 5. Detection Validation

During the laboratory experiment, Cequence
identified PIX-related sensitive data in
the monitored API endpoint.

The platform displayed sensitive data
classification associated with PIX keys.

## 6. Security Analysis

The custom Sensitive Data Expression supports
the identification of PIX-related data patterns.

Pattern matching alone does not confirm
whether a detected value represents an
active or valid PIX key.

## 7. Conclusion

The PIX_Key_Detection rule demonstrates
how Cequence Security can classify PIX-related
data within monitored API traffic.

This experiment supports practical learning
in API security monitoring and sensitive
data identification.
