C10N Release Roadmap
====================

First Release, ver 1.0 
----------------------

Features:

* [[Annotation-based messages|overview#wiki-c10n-using-annotations]]
* [[A default set of annotations|overview#wiki-c10n-using-annotations]] for each of the default locales in
[`Locale`][LocaleAPI]. (like, `Locale.ENGLISH`, `Locale.JAPANESE`, etc.)
* Ability to [[use custom annotations|overview#wiki-c10n-configuring-annotations-custom]] and custom locales
* [[Customisation of locale retrieval logic|overview#wiki-c10n-locale-provider]] (`LocaleProvider`)
* [[Guice support|overview#wiki-c10n-guice-configuration]] (separate jar: c10n-ext-guice.jar)

1.1 Release
-----------

Features:

* [[Resource bundle support|overview#wiki-c10n-using-bundles]]
* [[Tools for testing|tools]] (separate jar)
 * Checking for duplicates
 * Checking for missing/untranslated resources
* New features:
 * [[Parameter filters and enum translation|parameter-filters]]
 * [[Reading messages from external files|overview#wiki-c10n-external-resources]]
 * [[Disabling message formatting|overview#wiki-c10n-disable-formatting]]
* API improvements:
 * [[Specify locale at message proxy creation time|overview#wiki-c10n-changing-locale]]
* Other:
 * Better integration with Play 2.0 development environment ([#3](https://github.com/rodionmoiseev/c10n/issues/3))
 * Annotations directly on delegates (especially useful in Scala) ([#10](https://github.com/rodionmoiseev/c10n/issues/10))

Future Releases, ver 1.2+
-----------------------

Some planned features:

* Tools for testing (separate jar)
 * [Ant][ant] and [Gradle][gradle] plugins
* Additional c10n-interface extensions:
 * Advanced plurals handling
 * Aiding of localisation for exceptions
 * Auto resolving of external resources ([#16](https://github.com/rodionmoiseev/c10n/issues/16))
* Benchmarks and performance improvements: caching, etc.

 [LocaleAPI]: http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html "Locale API JDK6"
 [ant]: http://ant.apache.org/ "Apache Ant"
 [gradle]: http://www.gradle.org/ "Gradle - Build automation tool"