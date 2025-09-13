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
**Certificate Request and Enrolment Process:**
* **Certificate Request: New PKI (DOTL) Test AP certificate** by raising ticket in [OpenPeppol Service Desk](https://openpeppol.atlassian.net/servicedesk/customer/portal/1) 
  * You need to mention your choice for "**Certificate Enrolment Method**" i.e., "**Web Based Enrolment**" or "**CSR Based Enrolment**". For details, refer: https://openpeppol.atlassian.net/wiki/spaces/OPMA/pages/4439080961/Peppol+PKI+2025+-+Issuing+and+Enrolment+Process
* **Enrolment Process**: 
  * **Web Based Enrolment**: _**DOTL** web-based enrolment process is similar to existing **MPKI** based enrolment (process is similar though UI is different)_ **but** considered as less secure way of issuing the private key pair since it needs to happen on a computer that is connected to the Internet and web browser. So, recommendation is to use CSR Based Enrolment. 
  * **CSR Based Enrolment:** This method allows for generation of the private key-pair on an **offline** computer where the **private key does not need to leave the offline environment**. Instead, a **Certificate Signing Request (CSR)** is generated from the private key and then **uploaded to the DigiCert portal**.
     * **General guidance to generate PKCS#12 keystore using CSR based Enrolment**. _**Note** that this is example illustration only, please follow general guidance from OpenPeppol when in doubt._
       * **Generate a private key**: `openssl genpkey -algorithm RSA -out private_key.key -aes256`
       * **Retrieve CSR from from the private key**: `openssl req -new -key private_key.key -out private_key.csr -subj "/C=BE“`
       * You can verify CSR with tools like: https://redkestrel.co.uk/tools/decoder or https://ssltools.godaddy.com/views/csrDecoder or https://www.sslchecker.com/csr/decode  
       * **Meanwhile you might have received "enrolment code" via SMS from "OpenPEPPOL" and email from "no-reply@digicert.com" with subject "Certificate enrollment confirmation" containing link.**
       * Follow the link, Authenticate enrollment with "Seat ID" and "Enrollment Code", click next, enter your CSR and click "Submit". A signed certificate in PKCS#7 format is returned (in both **DER** and **PEM** format). **Download** Signed Certificate. 
       * **Bundle PKCS#7 format** "**signed certificate**" with "**private key**". This can be done like: `openssl pkcs12 -export -inkey private_key.key -in Certificate_PKCS7_PEM_ABC.pem -out POP000001_NEW_PKI_Test_AP.p12 -name cert`, where "Certificate_PKCS7_PEM_ABC.pem" is signed certificate you downloaded from DigiCert in PEM format.	

***
	