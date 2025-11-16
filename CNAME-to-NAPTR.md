# Enabling NAPTR Lookup in Oxalis-NG
For [Oxalis-NG v1.1.1](https://github.com/OxalisCommunity/oxalis-ng/releases/tag/v1.1.1) and earlier versions, NAPTR lookup can be enabled by adding the following property to the `oxalis.conf` file:
`lookup.locator.class=network.oxalis.vefa.peppol.lookup.locator.BdxlLocator`

Starting from Oxalis-NG v1.2.0, NAPTR lookup is the default lookup mechanism. Therefore, No NAPTR lookup specific configuration is required in the `oxalis.conf` file.