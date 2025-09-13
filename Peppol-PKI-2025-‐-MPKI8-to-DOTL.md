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