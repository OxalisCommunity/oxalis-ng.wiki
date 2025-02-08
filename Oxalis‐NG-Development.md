Note that the Oxalis "head" revision on *master* branch is often in "flux" and should be considered a "nightly build".
The official releases are tagged and may be downloaded by clicking on [Tags](https://github.com/OxalisCommunity/oxalis-ng/tags).

* Make sure [Maven 3+](http://maven.apache.org/) is installed
* Make sure [JDK 11](http://www.oracle.com/technetwork/java/javase/) is installed (Development base version)
* Pull the version of interest from [GitHub](https://github.com/OxalisCommunity/oxalis-ng).
* From `oxalis-ng` root directory run : `mvn clean install -Pdist`
* Locate assembled artifacts in `oxalis-ng-dist/oxalis-ng-distribution/target/oxalis-ng-distribution-<version.number>-distro/`