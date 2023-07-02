You can find the artifact on [Jitpack](https://jitpack.io/#Rushyverse/core).
Use the version you prefer by following the tutorial on jitpack and replacing `{version}` below.

The newest version can be found [here ![](https://jitpack.io/v/Rushyverse/core.svg)](https://jitpack.io/#Rushyverse/core)

# Gradle (groovy)

```groovy
repositories {
    maven {
        url "https://jitpack.io"
    }
}

dependencies {
    api("com.github.Rushyverse:core:{version}")
}
```

# Gradle (kotlin)

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    api("com.github.Rushyverse:core:{version}")
}
```

# Maven

```xml
<project>
    <repositories>
        <repository>
            <id>jitpack</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>com.github.Rushyverse</groupId>
            <artifactId>core</artifactId>
            <version>{version}</version>
        </dependency>
    </dependencies>
</project>
```
