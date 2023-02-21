Firstly, you should modify the version of the project in [gradle.properties](https://github.com/Rushyverse/core/blob/main/gradle.properties) file by changing
the `version` property.

If you want to modify the project locally and use it in your project, you need to publish it in a local repository with the following command:

```bash
gradlew publishToMavenLocal
```

# Use your new version

When the publication is done, you can use the library in your project using the following configuration :

**Replace `{version}` by the version in the [gradle.properties](https://github.com/Rushyverse/core/blob/main/gradle.properties) file used during publish.**

## Gradle (groovy)

```groovy
repositories {
    mavenLocal()
}

dependencies {
    api("com.github.Rushyverse:core:{version}")
}
```

## Gradle (kotlin)

```kotlin
repositories {
    mavenLocal()
}

dependencies {
    api("com.github.Rushyverse:core:{version}")
}
```

## Maven

```xml
<project>
    <repositories>
        <repository>
            <id>mavenLocal</id>
            <url>file://${user.home}/.m2/repository</url>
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

# Build

To build the project, you need to use the gradle app ([gradlew.bat](https://github.com/Rushyverse/core/blob/main/gradlew.bat) for windows
and [gradlew](https://github.com/Rushyverse/core/blob/main/gradlew) for Linux).
`gradlew` is a wrapper to run the gradle command without installing it on our computer.

```shell
gradlew build
```

The jar will be created in the build/libs folder.

# Test

The code is tested using JUnit and can be executed using the following command:

```bash
gradlew test
```