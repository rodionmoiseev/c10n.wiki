Contributing to C10N
====================

C10N uses [gradle][gradle] build tool for compiling, running tests and building jars, etc.
Please get yourself the latest version from the website (tested with 1.0-milestone-9).

For Eclipse users:
------------------

Follow these steps to set up c10n in Eclipse:

1. Checkout the sources. Let's say to `/home/rodion/c10n`.
2. Generate Eclipse settings files (`.project`, `.classpath`, etc.) by running:
```
$ cd /home/rodion/c10n/master
$ gradle eclipse
```
3. Import the projects into Eclipse: 
 1. Choose *File > Import > Existing Projects into Workspace*
 2. Set *Select root directory:* to `/home/rodion/c10n`
 3. Check all projects (`core`, `master`, etc.) and click *Finish*

You can re-generate Eclipse settings files with:

```
$ gradle cleanEclipse eclipse
```

and then *Refresh* all projects in Eclipse to see the changes.

For IntelliJ IDEA users:
------------------------

*Under construction*

 [gradle]: http://www.gradle.org/ "Gradle - Build automation tool"