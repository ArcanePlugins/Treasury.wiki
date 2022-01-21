# Page Information

<table>
    <tr>
        <th>Page Completion</th>
        <th>Valid as of</th>
        <th>Notes</th>
    </tr>
    <tr>
        <td>🟢 100%</td>
        <td>v1.0.0</td>
        <td>None</td>
    </tr>
</table>

# Quick Navigation

Click on a link to navigate.

* [MrIvanPlays Repository](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#mrivanplays-repository)
  * [Maven Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#maven)
  * [Gradle Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#gradle)
* [JitPack Repository](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#jitpack)
  * [Maven Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#maven-1)
  * [Gradle Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#gradle-1)
* [CodeMC Repository](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#codemc)

# Maven Dependency Guide

## [MrIvanPlays Repository](https://mrivanplays.com/)

This is Treasury's primary repository since it has high uptime and the owner, MrIvanPlays, also happens to be one of Treasury's maintainers. This means we can quickly address any issues with the repository, especially relative to the other repositories we make available.

We also offer CodeMC and JitPack for additional redundancy and to offer more choice to developers.

### Maven

Add the repository:

```xml
<repositories>
    <repository>
        <id>other-developers</id>
        <url>https://repo.mrivanplays.com/repository/other-developers/</url>
    </repository>
</repositories>
```

Add the dependency:

> ⚠️ **Make sure you change the version!** The latest API verison is listed on Treasury's resource page on SpigotMC.

> 🪣 If you want to use platform-specific API features, change the Artifact ID as well.

```xml
<dependencies>
    <dependency>
        <groupId>me.lokka30</groupId>
        <artifactId>treasury-api</artifactId>
        <version><!-- PUT THE LATEST API VERSION HERE --></version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Gradle

Add the repository:

```gradle
repositories {
    maven { url 'https://repo.mrivanplays.com/repository/other-developers/' }
}
```

Add the dependency:

> ⚠️ **Make sure you change the version!** The latest API verison is listed on Treasury's resource page on SpigotMC.

> 🪣 If you want to use platform-specific API features, change the Artifact ID as well.

```gradle
dependencies {
    compileOnly "me.lokka30:treasury-api:PUT-THE-LATEST-API-VERSION-HERE"
}
```

## [JitPack](https://jitpack.io)

> [Treasury on JitPack](https://jitpack.io/#lokka30/Treasury)

### Maven

Add the repository:

```xml
<repositories>
    <repository>
        <id>JitPack</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Add the dependency:

> ⚠️ **Make sure you change the version!** The latest API verison is listed on Treasury's resource page on SpigotMC.

> 🪣 If you want to use platform-specific API features, change the Artifact ID as well.

```xml
<dependencies>
    <dependency>
        <groupId>com.github.lokka30.treasury</groupId>
        <artifactId>treasury-api</artifactId>
        <version><!-- PUT THE LATEST API VERSION HERE --></version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Gradle

Add the repository:

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```

Add the dependency:

> ⚠️ **Make sure you change the version!** The latest API verison is listed on Treasury's resource page on SpigotMC.

> 🪣 If you want to use platform-specific API features, change the Artifact ID as well.

```gradle
dependencies {
    compileOnly "com.github.lokka30.treasury:treasury-api:PUT-THE-LATEST-API-VERSION-HERE"
}
```

## [CodeMC](https://codemc.io)

> 🙁 Currently unavailable, as our request is pending.

