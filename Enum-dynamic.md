Ideas: Internationalising Enums and Instance Types, etc.
========================================================

Localising Enums
----------------

The basic idea is to provide localisations for instances of Enums and possibly other *case* types.
For example:

```java
enum Language{
  English, 
  Russian
}

interface Profile{
  @En("I speak {0} and {1}")
  @Ru("Ya govoryu po-{0} i po-{1}")
  String iSpeak(Language lang1, Language lang2);
}

void main(){
  Profile p = C10N.get(Profile.class);
  System.out.println(p.iSpeak(Language.English, Language.Russian));
}
```

It feels very natural to use `Enum`s in such case, but `Enum` itself also requires localisation.

The solution is to apply annotations with localised text directly to `Enum` field declarations:

```java
enum Language{
  @En("English")
  @Ru("angliski")
  English, 

  @En("Russian")
  @Ru("russki")
  Russian
}
```

This would work nicely in most situations. 

There is still a challenge of context sensitive localisation. For instance, the word *English* in  `"I speak English"` and in `"I speak the English language"` is the same word in English but would have different form in Russian: `"po-angliski"` and `"Angliskiy"` respectively.

<a name="wiki-locale-sensitive-conversion"/>
Complex Locale-sensitive Conversion
-----------------------------------

Requirement:

Create complex formatting based on the locale.

Some examples:

* `distance(0.91)` could be localised as
 1. `"0.91 meters"` for the metric system
 2. `"1 yard"` for the imperial unit system

As such conversions can be of arbitrary complexity, the localisation
mechanism must be very flexible.

Possible solution:

```java
/*
 * Declare a c10n conversion function
 */
interface Units{
  @C10NDef("{0} meters")
  String distance(int amount);
}

/*
 * Bind your own locale sensitive implementations
 */
void main(){
  ...
  C10N.configure(new C10ConfigBase(){
    @Override
    public void configure(){
      bindFunc(Units.class)
        .to(Locale.ENGLISH, new ImperialUnits()) //or ImperialUnits.class
        // Optional fallback. 
        // If not specified will be rendered as specified by @C10NDef
        .fallbackTo(new MetricUnits());
    }
  });
}

/*
 * Provide your implementations
 */
public class ImperialUnits implements Units{
  @Override
  String distance(int amount){
    return Float.toString(amount / 0.91f) + " yards";
  }
}
```