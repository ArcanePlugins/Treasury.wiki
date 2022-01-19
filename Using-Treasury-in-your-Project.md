# Methods

* **Maven**
  * The recommended and supported method.
  * See the instructions below for adding the Maven Dependency to your project. It's very simple :)

* **Adding external JAR**
  * Not recommended, nor supported, but it is a possible method.
  * Involves downloading the latest version of Treasury, and adding it as an external JAR to your project.
  * Documentation will not be provided for this method.

# Maven Dependency

## Add repository

### MrIvanPlays's repository (main)
Add the `repository` to your `repositories` list in `pom.xml`.
```xml
<repositories>
    <repository>
        <id>other-developers</id>
        <url>https://repo.mrivanplays.com/repository/other-developers/</url>
    </repository>
<repositories>
```

## Add dependency
Add the `dependency` to your `dependencies` list in `pom.xml`.

⚠️ **Make sure to change the version!**

If you want to use platform-specific API features, change the artifact id too.

```xml
<dependencies>
    <dependency>
        <groupId>me.lokka30</groupId>
        <!-- Artifact id could also be treasury-api-<platform> -->
        <artifactId>treasury-api</artifactId>
        <version><!-- PUT THE LATEST API VERSION HERE --></version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```