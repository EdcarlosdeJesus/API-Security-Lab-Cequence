# Financial Value Detection - Cequence Security

## 1. Overview

This document describes the custom Sensitive Data
Expression (SDE) configured in Cequence Security
to identify financial value patterns in API traffic.

## 2. Rule Configuration

| Parameter | Value |
|-----------|-------|
| Rule Name | Financial_Value |
| Region | Global |
| Status | Enabled |
| Regex Pattern | `\d+\.\d{2}` |
| Keywords | valor, valores, Value |
| Mask Data | Yes |
| Masking Method | Format Preserving Encryption |

## 3. Regular Expression

```regex
\d+\.\d{2}
```

### Regex Explanation

The expression identifies numeric sequences
containing a decimal point followed by
two decimal digits.

Pattern components:

- `\d+`: One or more digits.
- `\.`: Literal decimal point.
- `\d{2}`: Exactly two decimal digits.

Example:

`1500.50`

The configured keywords provide context
for identifying financial value fields.

The regular expression alone does not
confirm that a matched number represents
a financial transaction.

## 4. Example Test Payload

```json
{
  "value": "1500.50",
  "paymentDetails": {
    "method": "PIX",
    "status": "PENDING"
  }
}
```

The payload contains synthetic financial
data used for laboratory testing.

## 5. Detection Validation

During the laboratory experiment, Cequence
identified financial-related data associated
with the monitored API endpoint.

Observed information:

- Endpoint: POST /anything/Value
- Sensitive Data Classification: FINANCIA
- Response Field: json.value
- Detection Labels: FINANCIA, VALUE

## 6. Security Analysis

The experiment demonstrates how custom
Sensitive Data Expressions can support
financial-related field classification
in API traffic.

The detection result does not independently
confirm a financial data leak or security
vulnerability.

## 7. Conclusion

The Financial_Value rule demonstrates
how Cequence Security can identify and
classify financial value patterns in
monitored API traffic.
