Downloading C10N
================

Latest Release Version: 1.1
----------------------------

Please use the latest release version 1.1.

Just grab the `c10n-core-1.1.jar` from [master/c10n-mvn-repo/releases/c10n/c10n-core/1.1][1.1-repo] folder, or use one of methods below.

Currently there are three jars for you to download:

1. `c10n-core` - Contains the main API and functionality (required)
2. `c10n-ext-guice` - Contains Guice integration module (optional)
3. `c10n-tools` - Contains c10n inspection module primarily for unit testing (optional)

### Maven

Add the dependency and repository to your `pom.xml`.

```xml
<dependency>
  <groupId>c10n</groupId>
  <artifactId>c10n-core</artifactId>
  <version>1.1</version>
</dependency>
<!-- optional Guice integration module -->
<dependency>
  <groupId>c10n</groupId>
  <artifactId>c10n-ext-guice</artifactId>
  <version>1.1</version>
</dependency>
<!-- optional c10n tools module -->
<dependency>
  <groupId>c10n</groupId>
  <artifactId>c10n-tools</artifactId>
  <version>1.1</version>
</dependency>
```

And somewhere in `<repositories> ... </repositories>` add:

```xml
<repository>
  <id>c10n-releases</id>
  <name>C10N Releases</name>
  <url>https://raw.githubusercontent.com/rodionmoiseev/c10n/master/c10n-mvn-repo/releases</url>
  <layout>default</layout>
  <releases>
    <enabled>true</enabled>
    <updatePolicy>always</updatePolicy>
    <checksumPolicy>warn</checksumPolicy>
  </releases>
  <snapshots>
    <enabled>false</enabled>
    <updatePolicy>never</updatePolicy>
    <checksumPolicy>fail</checksumPolicy>
  </snapshots>
</repository>
```

### Gradle

Add to your `build.gradle`.

```groovy
repositories{
  maven{
    url "https://raw.githubusercontent.com/rodionmoiseev/c10n/master/c10n-mvn-repo/releases"
  }
}

dependencies {
  compile group: 'c10n', name: 'c10n-core', version: '1.1'
  //Optional Guice integration module
  compile group: 'c10n', name: 'c10n-ext-guice', version: '1.1'
  //Optional c10n tools module
  compile group: 'c10n', name: 'c10n-tools', version: '1.1'
}
```

### SBT

Add the dependency and the resolver to your `Build.scala`.

```scala
"c10n" % "c10n-core" % "1.1" withSources()
resolvers += "C10N" at "https://raw.githubusercontent.com/rodionmoiseev/c10n/master/c10n-mvn-repo/releases/"
```

Older Versions
--------------

Version 1.0 can be found here: [master/c10n-mvn-repo/releases/c10n/c10n-core/1.0][1.0-repo]

Latest Development Snapshot
---------------------------

Just grab the latest snapshot jar from [master/c10n-mvn-repo/snapshots/c10n/c10n-core/1.2-SNAPSHOT][1.2-SNAPSHOT-repo] folder, or use one of methods below.

### Maven

Add the dependency and repository to your `pom.xml`.

```xml
<dependency>
  <groupId>c10n</groupId>
  <artifactId>c10n-core</artifactId>
  <version>1.2-SNAPSHOT</version>
</dependency>
<!-- optional Guice integration module -->
<dependency>
  <groupId>c10n</groupId>
  <artifactId>c10n-ext-guice</artifactId>
  <version>1.2-SNAPSHOT</version>
</dependency>
<!-- optional c10n tools module -->
<dependency>
  <groupId>c10n</groupId>
  <artifactId>c10n-tools</artifactId>
  <version>1.2-SNAPSHOT</version>
</dependency>
```

And somewhere in `<repositories> ... </repositories>` add:

```xml
<repository>
  <id>c10n-snapshots</id>
  <name>C10N Snapshots</name>
  <url>https://raw.githubusercontent.com/rodionmoiseev/c10n/master/c10n-mvn-repo/snapshots</url>
  <layout>default</layout>
  <releases>
    <enabled>false</enabled>
    <updatePolicy>always</updatePolicy>
    <checksumPolicy>warn</checksumPolicy>
  </releases>
  <snapshots>
    <enabled>true</enabled>
    <updatePolicy>never</updatePolicy>
    <checksumPolicy>fail</checksumPolicy>
  </snapshots>
</repository>
```

### Gradle

Add to your `build.gradle`.

```groovy
repositories{
  maven{
    url "https://raw.githubusercontent.com/rodionmoiseev/c10n/master/c10n-mvn-repo/snapshots"
  }
}

dependencies {
  compile group: 'c10n', name: 'c10n-core', version: '1.2-SNAPSHOT'
  //Optional Guice integration module
  compile group: 'c10n', name: 'c10n-ext-guice', version: '1.2-SNAPSHOT'
  //Optional c10n tools module
  compile group: 'c10n', name: 'c10n-tools', version: '1.2-SNAPSHOT'
}
```

### SBT

Add the dependency and the resolver to your `Build.scala`.

```scala
"c10n" % "c10n-core" % "1.2-SNAPSHOT" withSources()
resolvers += "C10N" at "https://raw.githubusercontent.com/rodionmoiseev/c10n/master/c10n-mvn-repo/snapshots/"
```

 [1.2-SNAPSHOT-repo]: https://github.com/rodionmoiseev/c10n/tree/master/c10n-mvn-repo/snapshots/c10n/c10n-core/1.2-SNAPSHOT "1.2-SNAPSHOT repository"
 [1.0-repo]: https://github.com/rodionmoiseev/c10n/tree/master/c10n-mvn-repo/releases/c10n/c10n-core/1.0 "1.0 repository"
 [1.1-repo]: https://github.com/rodionmoiseev/c10n/tree/master/c10n-mvn-repo/releases/c10n/c10n-core/1.1 "1.1 repository"
