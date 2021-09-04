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

**Add test code in your file (e.g. `Hello.kt`):**

```kotlin
import iofXml.v3.StartTimeAllocationRequest

fun main(args: Array<String>) {
    println(StartTimeAllocationRequest())
}
```

**Compile and run:**

```shell
mvn clean compile && mvn exec:java -Dexec.mainClass=org.example.HelloKt
```