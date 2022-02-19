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

> ℹ️ To use Treasury in your project, you'll need to import it so your IDE recognizes the API's code. 

# Quick Navigation

> ℹ️ Click on a link to navigate.

## [Dependency Guide](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#dependency-guide-1)

1. [MrIvanPlays Repository](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#mrivanplays-repository)
    * [Maven Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#maven)
    * [Gradle Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#gradle)
2. [CodeMC Repository](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#codemc)
    * [Maven Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#maven-1)
    * [Gradle Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#gradle-1)
3. [JitPack Repository](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#jitpack)
    * [Maven Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#maven-2)
    * [Gradle Setup](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#gradle-2)

## [Available APIs](https://github.com/lokka30/Treasury/wiki/Using-Treasury-in-your-Project#economy-api)
* [Economy API](https://github.com/lokka30/Treasury/wiki/Treasury's-Economy-API)

# Dependency Guide

## [MrIvanPlays Repository](https://mrivanplays.com/)

> ℹ️ MrIvanPlays is a Treasury maintainer, who is kindly hosting a maven repository with Treasury on it, also hosting Treasury's javadocs and a jenkins job, where you can download Treasury plugin from. It has high uptime and speed, and Ivan is very easy to contact if there are any issues. In addition to Ivan's repository, we also support using the alternative repositories (listed below) to achieve additional redundancy and more choice for developers. It has the least load out of all of the repositories listed, so it should also be the fastest to build.

### Maven

If you are using any other library of MrIvanPlays's, you can replace your current repo.mrivanplays.com repository with:

```xml
<repositories>
    <repository>
        <id>maven-all</id>
        <url>https://repo.mrivanplays.com/repository/maven-all/</url>
    </repository>
</repositories>
```

Otherwise this is the repository you want to use to pull Treasury:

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

If you are using any other library of MrIvanPlays's, you can replace your current repo.mrivanplays.com repository with:

```gradle
repositories {
    maven { url 'https://repo.mrivanplays.com/repository/maven-all/' }
}
```

Otherwise this is the repository you want to use to pull Treasury:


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

## [CodeMC](https://codemc.io)

> [Treasury on CodeMC](https://ci.codemc.io/job/lokka30/job/Treasury/)

CodeMC is a respected community which kindly offers a CI and Nexus repository, both of which Treasury utilizes.

### Maven

Add the repository:

```xml
<repositories>
    <repository>
        <id>CodeMC</id>
        <url>https://repo.codemc.org/repository/maven-public</url>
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
    maven { url 'https://repo.codemc.org/repository/maven-public' }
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

> # ⚠️ JitPack is not serving the latest commit for v1.1.0 for some reason, even after commanding it to delete the build a few times. Use the MrIvanPlays or CodeMC repository instead (make sure to also edit the dependency).

> [Treasury on JitPack](https://jitpack.io/#lokka30/Treasury)

For those who just want a third option - we've got you covered. JitPack can build specific commits, releases, branches, etc for you, upon request.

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

# Available APIs

## [Economy API](https://github.com/lokka30/Treasury/wiki/Treasury's-Economy-API)

Treasury's Economy API is designed to be a direct upgrade to Vault's, unlocking far more potential with any plugin that interfaces with the server's economy.

> ### ...more APIs are on their way! :smiley:...