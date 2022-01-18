# Maven Dependency

## Add repository

### MrIvanPlays's repository (main)
```xml
<repositories>
    <repository>
        <id>other-developers</id>
        <url>https://repo.mrivanplays.com/repository/other-developers/</url>
    </repository>
<repositories>
```

## Add dependency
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