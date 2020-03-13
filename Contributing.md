Contributing to C10N
====================

C10N uses [gradle][gradle] build tool for compiling, running tests and building jars, etc.
Please get yourself the latest version from the website (tested with 1.3).

For IntelliJ IDEA (11.1 or newer) users:
----------------------------------------

You are highly recommended to use the latest version of IntelliJ IDEA
as it contains full round-trip support for Gradle-based projects.

1. Checkout the sources. Let's say to `/home/rodion/c10n`.
2. Choose *File > New project ... > Import project from external model*
3. Choose *Gradle*
4. Point it to `/home/rodion/c10n/master/build.gradle`
5. Rest of settings may stay unchanged

To update changes to the dependencies, pull out the *JetGradle* from the right
and click *Refresh Gradle Project*.

For Eclipse users:
------------------

Apologies, Eclipse support was temporarily removed due to migration to Java11.
Support will be coming soon. Thank you for you patience.

How to build
------------

To build and test the core project:

```
$ cd core
$ gradle build
```

To create jars (omit the jar tasks that you don't need):

```
$ cd core
$ gradle jar sourcesJar guiceJar guiceSourcesJar
```

 [gradle]: http://www.gradle.org/ "Gradle - Build automation tool"