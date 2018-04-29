Publish artifact in sonatype central maven repository:

> https://www.scala-sbt.org/release/docs/Using-Sonatype.html

---

Go inside SBT:

> sbt

Open repo in staging:

> sonatypeOpen "co.pragmati" "swagger-ui-akka-http-stg"),

Publish a GPG-signed artifact to Sonatype:

> publishSigned

Do close and promote at once:

> sonatypeRelease

Artifact available in Maven Central repository: 

> https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22swagger-ui-akka-http_2.11%22