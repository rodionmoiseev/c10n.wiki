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

 [LocaleAPI]: http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html "Locale API JDK6"