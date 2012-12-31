Localising Enums in Method Parameters
=====================================

_Since 1.1_

Motivation
----------

Sometimes you need to have a localised representation for a set of
values, usually defined as java Enums. For instance, consider the
following case:

```java
enum Language{
  English, 
  Russian,
  // more languages ...
}

interface Profile{
  /**
   * We wish to call this method as
   *   iSpeak(Language.Russian)
   * to produce:
   *   "I speak Russian"
   * in English locale and
   *   "Я говорю по-русски"
   * in Russian locale.
   */
  @En("I speak {0}")
  @Ru("Я говорю по-{0}")
  String iSpeak(Language lang);
}
```

Enum Filter Mapping
-------------------

This can be achieved, using filter mapping for enums. C10N filters allow you to
execute custom logic on method parameters before the get substituted in the message.

Using the [C10NFilters.enumMapping](https://github.com/rodionmoiseev/c10n/blob/master/core/src/main/java/c10n/C10NFilters.java#L114)
filter, enums translation can be looked up from typical C10N interface methods, using a predefined
enum-name-to-method-name mapping convention.

The full set-up would look like this:

1) Create a c10n interface containing your enum translations. Note that enum names and method names match.

```java
@C10NMessages
interface LanguageMsg{
  @En("English")
  @Ru("английски")
  String english();

  @En("Russian")
  @Ru("русски")
  String russian();
}
```

2) Tell C10N to apply enum filter (see javadoc for more explanation)

```java
void configure(){
  bindFilter(C10NFilters.enumMapping(Language.class, LanguageMsg.class), Language.class);
}
```

3) Try it

```java
public static void main(){
  C10N.configure(new C10NConfigBase(){
    //... filter binding as above ...
  });
      
  Profile profile = C10N.get(Profile.class);
  System.out.println(profile.iSpeak(Language.Russian));
}
```

Method Mapping Rules
--------------------

Enum values are mapped to c10n interface methods in the following order:

1. Method name matches "<Enum class name>_<Enum value name>". e.g `language_russian()`
2. Method name matches "<Enum value name>" e.g. `russian()`

_Restrictions:_ 
* Method mapping is case-insensitive.
* Mapped methods cannot take any arguments. Methods with arguments will be excluded from mapping.
* If mapping for one or more values is not found, a run-time exception will be thrown.