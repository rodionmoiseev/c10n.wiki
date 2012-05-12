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
  @Ru("Я говорю по-{0} и по-{1}")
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
  @Ru("Английский")
  English, 

  @En("Russian")
  @Ru("Русский")
  Russian
}
```

This would work nicely in most situations. 

There is still a challenge of context sensitive localisation. For instance, the word *English* in  `"I speak English"` and in `"I speak the English language"` is the same word in English but would have different form in Russian: `"По-английски"` and `"Английский"` respectively.