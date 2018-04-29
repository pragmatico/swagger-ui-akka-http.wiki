Publish artifact in sonatype central maven repository:

> https://www.scala-sbt.org/release/docs/Using-Sonatype.html

---
## Release instructions

### Option 1 - using sonatype release plugin configured in project

> sbt release

### Option 2 - manual release

Go inside SBT:

> sbt

Open repo in staging:

> sonatypeOpen "co.pragmati" "swagger-ui-akka-http-stg"

Publish a GPG-signed artifact to Sonatype:

> publishSigned

Do close and promote at once:

> sonatypeRelease

Artifact available in Maven Central repository: 

> https://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22co.pragmati%22%20AND%20a%3A%22swagger-ui-akka-http_2.12%22