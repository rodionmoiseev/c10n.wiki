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

Future Releases, ver 1.1+
-----------------------

Some planned features:

* Tools for testing (separate jar)
 * Checking for duplicates
 * Checking for missing/untranslated resources
* Additional c10n-interface extensions:
 * Enums and dynamic translations. [[The idea|enum-dynamic]]
 * Advanced plurals handling
 * Aiding of localisation for exceptions
 * Reading messages from external files
* Benchmarks and performance improvements: caching, etc.
* Resource bundle support 
 * Resource bundle tools (separate jar)
  * Round-trip source generation for IDE-powered refactoring of c10n interfaces
  * [Ant][ant] and [Gradle][gradle] plugins

 [LocaleAPI]: http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html "Locale API JDK6"
 [ant]: http://ant.apache.org/ "Apache Ant"
 [gradle]: http://www.gradle.org/ "Gradle - Build automation tool"