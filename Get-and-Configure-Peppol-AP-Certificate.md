***

> ## Table of Contents
> **[Peppol AP Certificate](#Peppol-AP-Certificate)**<br>
> **[How certificate used in Oxalis?](#How-certificate-used-in-Oxalis?)**<br>
> **[How can I obtain an AP certificate for my Access Point?](#How-can-I-obtain-an-AP-certificate-for-my-Access-Point?)**<br>
   >**[Example Configuration](#Example-Configuration)**<br>

***
## Peppol AP Certificate

Peppol has defined a PKI structure which allows for prudent governance of the access points, the SMP's and so on. Every low-level message passed between access points and between the access point and the SMP, are signed with digital certificates. There is a "Test" and "Production" hierarchy of certificates. When OpenPeppol issue AP certificate, it is signed with the *intermediate* AP certificate.

## How certificate used in Oxalis?
Oxalis validates your AP certificate as part of startup and configures your installation accordingly. You need only to supply your own certificate (JKS or PKCS#12 keystore) holding the private key and the corresponding Peppol certificate with your public key embedded.

## How can I obtain an AP certificate for my Access Point?
1. Request PKI certificate in the [OpenPeppol Service Desk](https://openpeppol.atlassian.net/servicedesk/customer/portal/1/group/1/create/13). Only OpenPeppol Access Point members can obtain AP certificates. For details, refer [OpenPeppol Membership](https://peppol.org/join/membership/)
2. Follow instruction in [Introduction to the revised PKI Certificate infrastructure and issuing process](https://openpeppol.atlassian.net/wiki/spaces/OPMA/pages/193069072/Introduction+to+the+revised+PKI+Certificate+infrastructure+and+issuing+process) or updated link provided by OpenPeppol Support Team
3. Copy the generated JKS or PKCS#12 keystore to your ```$OXALIS_HOME``` directory
4. Update the configuration entry `oxalis.conf` available at ```$OXALIS_HOME```

### Example Configuration
```bash
oxalis.keystore: {
    path=POP000XXX_Test_AP.p12 <1>
    password = "<SOME-PASSWORD>" <2>
    key.alias = cert <3>
    key.password = "<SOME-PASSWORD>" <4>
}
```
1. JKS or PKCS#12 keystore filename
2. Password of key store provided during export from browser
3. Key alias found during inspection of key store
4. Password of key, normally the same as password for key store unless manually changed
