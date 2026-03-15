***
# NOTE: Migration has been postponed. Do not apply the changes until further notice

***
> ## Table of Contents
> **[OpenPeppol SML insourcing](#OpenPeppol-SML-insourcing)**<br>
> **[Migration Plan Review](#Migration-Plan-Review)**<br>
> **[Migration Plan for AP](#Migration-Plan-for-AP)**<br>
> **[Access Point Obligations](#Access-Point-Obligations)**<br>
> **[For Oxalis-NG Users](#For-Oxalis-NG-Users)**<br>
***

# OpenPeppol SML insourcing
OpenPeppol is in the process of insourcing the SML. 
This will require a migration of all registrations from the current SML of the European Commission (EC) to the new SML of OpenPeppol.

# Migration Plan Review
In order to have a smooth migration, a Migration Plan was drafted by OpenPeppol. Members are requested to review this and provide any feed back. The review period is **2 weeks** and ends on **4 March 2026**. All comments submitted in the review period will be processed and addressed by OpenPeppol. For details, refer: https://openpeppol.atlassian.net/wiki/spaces/RR/pages/5007212545/2026.02.18+SML+Migration+Plan+2026

***

Direct link to Migration plan Release candidate: https://openpeppol.atlassian.net/wiki/download/attachments/5007212545/OpenPeppol%20SML%20insourcing%20Migration%20plan%202026_v1.0-RC.pdf

# Migration Plan for AP
* **Before T1-AP**: Business as usual under the European Commission (EC) SML/SMK 
* **Between T1-AP and T2-AP**: AP Service providers **SHOULD** change from European Commission (EC) SML/SMK lookup domain names to Peppol SML/T-SML lookup domain names (Note: T-SML formerly known as SMK)
* **After T2-AP**: AP Service providers **MUST** use Peppol SML/T-SML lookup domain
<img width="948" height="226" alt="image" src="https://github.com/user-attachments/assets/65c888f2-54ad-475a-aa64-8d588414d7e1" />

**Mandatory Deadline**: Changes Must in production before 31st May 2026

# Access Point Obligations
**SML (Production) and T-SML (Test) lookup by APs**

<img width="969" height="613" alt="image" src="https://github.com/user-attachments/assets/f0b69bcd-9cda-4f48-a0e1-e81803db443e" />

# For Oxalis-NG Users
**NOTE: Please do NOT apply these changes Before T1-AP**

For Oxalis-NG (Oxalis) users, this is straight forward change as only configuration change is required in `oxalis.conf` file
***
**OpenPeppol T-SML - Test Environment**:

`lookup.locator.hostname = participant.sml.test.tech.peppol.org`
***
**OpenPeppol SML - Production Environment**:

`lookup.locator.hostname = participant.sml.prod.tech.peppol.org`
