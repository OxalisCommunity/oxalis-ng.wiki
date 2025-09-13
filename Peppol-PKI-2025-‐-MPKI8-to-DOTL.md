During 2025 H2, every Peppol Service Provider must replace the certificates it currently uses, which are issued under the current DigiCert "**M**anaged **PKI v8**"(**MPKI8**) root and intermediate certificate authorities (CAs), with certificates issued under the newly created “**D**igiCert **O**ne **T**rust **L**ifecycle” (**DOTL**) root and intermediate CAs. Since the new PKI (******DOTL******) cannot inherit old keys or certificates, every Service Provider must request new certificates under the new PKI (**DOTL**) CA chain for both the Test- and Production environments.

OpenPeppol will issue **Production certificates under DOTL only after a Service Provider**:
* **Must have** obtained **test certificate** from the **new PKI (DOTL), and** 
* **Must have demonstrated/proved full dual-capability (for both MPKI8 & DOTL) conformance in the Peppol Testbed** 

**Important Timelines**: 
* **T0 (2025-08-11 00:00:00 UTC) – Start Date:**
  * **[New PKI (DOTL) CA Chain](https://openpeppol.atlassian.net/wiki/x/AQDtAgE)** are made available
  * **Service providers** can obtain **test certificates** from the **new PKI (DOTL)** 
* **T1 (2026-02-11 00:00:00 UTC) – Target Date:** 
  * All Service Providers must have implemented the **dual capability to entrust both [new PKI (DOTL) CA chains](https://openpeppol.atlassian.net/wiki/spaces/OPMA/pages/4344053761/Peppol+PKI+2025+-+Certificate+Authorities) and [old PKI (MPKI8) CA chains](https://openpeppol.atlassian.net/wiki/spaces/OPMA/pages/193069072/Introduction+to+the+revised+PKI+Certificate+infrastructure+and+issuing+process)** 
  * _As per latest information, “dual capability” test suite is Not yet available in [OpenPeppol Testbed](https://www.testbed.peppol.org/changelog)_
* **T2 (2026-04-01 00:00:00 UTC) – Target Date:** 
  * All valid **old PKI (MPKI8)** certificates are revoked. 
  * All Service Providers must entrust only **[New PKI (DOTL) CA Chain](https://openpeppol.atlassian.net/wiki/x/AQDtAgE)**

***


**Access Point (AP) Obligations**
<img width="1170" height="320" alt="image" src="https://github.com/user-attachments/assets/9a06c995-065c-4158-b770-b50f05eb65dc" />

**Access Point (AP) Service Provider checklist**
* **From T0 (2025-08-11 00:00:00 UTC)** promptly request **new PKI (DOTL) Test AP certificate** by raising ticket in [OpenPeppol Service Desk](https://openpeppol.atlassian.net/servicedesk/customer/portal/1)
* **Before T1 (2026-02-11 00:00:00 UTC)** import **new PKI (DOTL) CA chain** into application trust store
* **Before T1 (2026-02-11 00:00:00 UTC)** replace **old PKI (MPKI8) Test AP certificate** with **new PKI (DOTL) Test AP certificate** in **non-production environment (DEV, QA, Test Environment)**. **Make sure** to update **Test SMP entries** to reflect this change. **Run and complete Peppol Testbed AP migration conformance tests.**
* **After T1 (2026-02-11 00:00:00 UTC)** (_and **passed Peppol Testbed AP migration conformance tests**_) request **new PKI (DOTL) Production AP certificate**
* **Before T2 (2026-04-01 00:00:00 UTC)** swap **old PKI (MPKI8) Production AP certificate** to **new PKI (DOTL) Production AP certificate** (_in production environment_). **Make sure** to **update SMP entries** to reflect this change
* **After T2 (2026-04-01 00:00:00 UTC)** remove **old PKI (MPKI8) CA chain from trust store**

***
