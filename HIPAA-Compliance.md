# HIPAA Compliance Requirements

The following features need to be implemented before this system is HIPAA compliant.

## Logging

### Login Attempts

* [Section 164.308(a)(5)(ii)(C)](https://www.law.cornell.edu/cfr/text/45/164.308) - Log-in monitoring (Addressable).  Procedures for monitoring log-in attempts and reporting discrepancies.

### Logouts/Deactivations
* [Section 164.312(b)](https://www.law.cornell.edu/cfr/text/45/164.312) - Audit Logging - Need to monitor logouts/deactivations for cross-reference - [More info](https://www.vmracks.com/resources/hipaa-compliant-hosting-insights/log-retention-requirements-for-hipaa-compliance/)

## Data protection
* It would be nice to mark a field as PHI, then provide seamless at-rest encryption. This will allow users to not have to encrypt the drive that the database is on. This can also be used to trigger the audit logging