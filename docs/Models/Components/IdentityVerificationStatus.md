# IdentityVerificationStatus

The partner's identity verification status. Null means not yet initiated.


## Values

Known values use native enum cases. An unrecognized value is returned as a `string` and can be passed back to the SDK.

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `Started`               | started                 |
| `Submitted`             | submitted               |
| `Approved`              | approved                |
| `Declined`              | declined                |
| `ResubmissionRequested` | resubmissionRequested   |
| `Expired`               | expired                 |
| `Abandoned`             | abandoned               |
| `Review`                | review                  |