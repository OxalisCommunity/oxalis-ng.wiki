***

> ## Table of Contents
> **[Customizing Oxalis](#Customizing-Oxalis)**<br>
> **[Extension Points](#Extension-Points)**<br>

***

## Customizing Oxalis 
### Plugin
Maven dependency
```
<dependency>
    <groupId>network.oxalis</groupId>
    <artifactId>oxalis-ng-api</artifactId>
    <version>{techversion}</version>
    <scope>provided</scope>
</dependency>
```
### Extension
Maven dependency
```
<dependency>
    <groupId>network.oxalis</groupId>
    <artifactId>oxalis-ng-commons</artifactId>
    <version>{techversion}</version>
    <scope>provided</scope>
</dependency>
```

## Extension Points
| Configuration        | Interface   | Default implementation |
|----------------------| ----        | ----------- |
| oxalis.error.handler | [ErrorTracker](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/error/ErrorTracker.java) | [QuietErrorTracker](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/error/QuietErrorTracker.java)
| oxalis.evidence.service | [EvidenceFactory](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/evidence/EvidenceFactory.java) | [RemEvidenceFactory](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/evidence/RemEvidenceFactory.java)
| oxalis.header.parser | [HeaderParser](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/header/HeaderParser.java) | [SbdhHeaderParser](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/header/SbdhHeaderParser.java)
| oxalis.lookup.service | [LookupService](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/lookup/LookupService.java) | [CachedLookupService](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-outbound/src/main/java/network/oxalis/ng/outbound/lookup/CachedLookupService.java)
| oxalis.persister.payload | [PayloadPersister](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/persist/PayloadPersister.java) | [DefaultPersister](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/persist/DefaultPersister.java)
| oxalis.persister.receipt |[ReceiptPersister](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/persist/ReceiptPersister.java) | [DefaultPersister](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/persist/DefaultPersister.java)
| oxalis.persister.handler | [PersisterHandler](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/persist/PersisterHandler.java) | [DefaultPersisterHandler](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/persist/DefaultPersisterHandler.java)
| oxalis.statistics.service | [StatisticsService](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/statistics/StatisticsService.java) | [NoopStatisticsService](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/statistics/NoopStatisticsService.java)
| oxalis.tag.generator | [TagGenerator](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/tag/TagGenerator.java) | [NoopTagGenerator](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/tag/NoopTagGenerator.java)
| oxalis.timestamp.service | [TimestampProvider](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/timestamp/TimestampProvider.java) | [SystemTimestampProvider](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/timestamp/SystemTimestampProvider.java)
| oxalis.transformer.detector | [ContentDetector](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/transformer/ContentDetector.java) | [XmlContentWrapper](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-outbound/src/main/java/network/oxalis/ng/outbound/transformer/XmlContentWrapper.java)
| oxalis.transformer.wrapper | [ContentWrapper](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/transformer/ContentWrapper.java) | [NoSbdhParser](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-legacy/oxalis-ng-document-sniffer/src/main/java/network/oxalis/ng/sniffer/document/NoSbdhParser.java)
| oxalis.transmission.verifier | [TransmissionVerifier](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-api/src/main/java/network/oxalis/ng/api/transmission/TransmissionVerifier.java) | [DefualtTransmissionVerifier](https://github.com/OxalisCommunity/oxalis-ng/blob/master/oxalis-ng-commons/src/main/java/network/oxalis/ng/commons/transmission/DefaultTransmissionVerifier.java)