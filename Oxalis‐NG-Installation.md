## Oxalis-NG Installation

* Make sure the latest version of Tomcat is installed. See [Detailed Oxalis-NG Installation Guide](https://github.com/OxalisCommunity/oxalis-ng/wiki/Detailed-Oxalis%E2%80%90NG-Installation-Guide) for additional details.
* Make sure that Tomcat is up and running on SSL at localhost:443 (_unless you terminate SSL in front of Tomcat_)
* Place ''your AP'' keystore is installed in some directory
* Create an `OXALIS_HOME` directory and edit the file `oxalis.conf`
* Add `OXALIS_HOME` environment variable to reference that directory
* Download the latest binary artifacts provided by Norstella/Oxalis Community either from [GitHub Release](https://github.com/OxalisCommunity/oxalis-ng/releases) or from [Maven Repo](https://repo1.maven.org/maven2/network/oxalis/oxalis-ng-distribution/).
* You can also build Oxalis-NG yourself (_see [Build from Source](ADDLINK), though Not recommended_)
* Deploy `oxalis-ng.war` to your Tomcat `webapps` directory. You can rename `oxalis-ng.war` war as per your wish
* To send a sample message, refer [Oxalis-NG Example Message Send](ADDLINK)
* Refer [Detailed Oxalis-NG Installation Guide](https://github.com/OxalisCommunity/oxalis-ng/wiki/Detailed-Oxalis%E2%80%90NG-Installation-Guide) for more additional details.
* To install or replace the Peppol certificate, see the [Get and Configure Peppol AP Certificate](https://github.com/OxalisCommunity/oxalis-ng/wiki/Get-and-Configure-Peppol-AP-Certificate).
* Oxalis is meant to be extended by means of plugin architecture rather than changing the Oxalis-NG source code. _Maintaining your copy of Oxalis-NG source code is Not recommended_