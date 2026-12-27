# SSN Detection - Cequence Security

## Overview

This document describes the custom Sensitive Data
Expression (SDE) configured in Cequence Security
to identify Social Security Number (SSN) patterns
in monitored API traffic.

## Rule Configuration

| Parameter | Value |
|-----------|-------|
| Rule Name | SSN detector |
| Region | Global |
| Detection Method | Regular Expression |
| Status | Enabled |
| Included Field | SSN |
| Data Masking | Enabled |
| Masking Method | Format Preserving Encryption |

## Regular Expression

```regex
\b\d{3}-\d{2}-\d{4}\b
```

## Regex Explanation

The expression identifies values following
the SSN format:

XXX-XX-XXXX

Pattern components:

- `\b`: Word boundary.
- `\d{3}`: Three digits.
- `-`: Hyphen separator.
- `\d{2}`: Two digits.
- `-`: Hyphen separator.
- `\d{4}`: Four digits.
- `\b`: Word boundary.

## Example Test Payload

```json
{
  "SSN": "000-00-0000"
}
```

The example contains synthetic data intended
for demonstration purposes.

## Detection Validation

During the laboratory experiment, Cequence
identified the SSN field in the monitored
API request body.

The endpoint inventory displayed the
SSN sensitive data classification.

## Security Analysis

This expression identifies values matching
an SSN-like structure.

A successful pattern match does not confirm
that the detected value represents a valid
Social Security Number.

## Conclusion

The custom Sensitive Data Expression
demonstrates how Cequence Security can
identify structured sensitive data patterns
within monitored API traffic.
