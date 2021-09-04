You can upload to Sonatype snapshot repo for yourself or others to test the snapshot version:

**Add sonatype snapshot repo:**

```xml
    <repositories>
        <repository>
            <id>ossrh</id>
            <name>OSS snapshots</name>
            <url>https://s01.oss.sonatype.org/content/repositories/snapshots</url>
        </repository>
    </repositories>
```

**Add snapshot depedency:**

```xml
    <dependencies>
        <dependency>
            <groupId>io.github.orienteering-oss</groupId>
            <artifactId>iofXml</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
    </dependencies>
```