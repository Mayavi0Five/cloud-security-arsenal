# HIPAA Compliance Framework

## What is HIPAA?
Health Insurance Portability and Accountability Act — US federal law 
protecting patient health information.

## Who Must Comply?
- Healthcare providers
- Health insurance companies  
- Healthcare clearinghouses
- Business Associates (cloud providers, software vendors)

## The Three Rules

### 1. Privacy Rule
Controls who can access Protected Health Information (PHI).
- Patients own their data
- Minimum necessary access principle
- Patient consent required for non-treatment use

### 2. Security Rule
Technical requirements for electronic PHI (ePHI):
- Encryption at rest and in transit
- Access controls and audit logs
- Automatic logoff
- Backup and disaster recovery

### 3. Breach Notification Rule
What happens when PHI is exposed:
- Notify affected individuals within 60 days
- Notify HHS (government) immediately
- Notify media if 500+ people affected in one state

## What is PHI?
Any information that can identify a patient combined with health data:
- Name + diagnosis
- Social Security Number + medical record
- Email address + prescription information
- IP address + health condition

## Penalties for Non-Compliance

| Violation Level | Minimum Fine | Maximum Fine |
|----------------|-------------|-------------|
| Unknowing | $100 | $50,000 |
| Reasonable cause | $1,000 | $50,000 |
| Willful — corrected | $10,000 | $50,000 |
| Willful — not corrected | $50,000 | $1,900,000 |

## HIPAA on AWS — Required Services
- **KMS** — encryption key management
- **CloudTrail** — audit logs of every action
- **GuardDuty** — threat detection
- **Macie** — finds exposed PHI in S3 buckets
- **VPC** — network isolation
- **IAM** — access control

## HIPAA on Azure — Required Services
- **Azure Key Vault** — encryption keys
- **Azure Monitor** — audit logging
- **Microsoft Defender for Cloud** — threat protection
- **Azure Policy** — compliance enforcement

## HIPAA on GCP — Required Services
- **Cloud KMS** — encryption
- **Cloud Audit Logs** — activity tracking
- **Security Command Center** — threat detection
- **VPC Service Controls** — data perimeter