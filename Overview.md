C10N Usage Overview
===================

With c10n, there are two ways to manage translated messages:

1. Store all your translations in source code [using annotated interfaces](#c10n-using-annotations)
2. Store translations in [Java resource bundles](#c10n-using-bundles), accesed via a special set of interfaces

Unless you really need to use resource bundles, give the annotation-based approach a try. 

<a name="wiki-c10n-using-annotations"/>
Storing translations in source code
-----------------------------------

Here's how a typical internationalised programme would look like:

```java
/**
 * All translations are bound to an interface method. Note the arguments.
 */
public interface Buttons{
  @En("OK")
  @Ru("Da")
  String ok();
  
  @En("Cancel")
  @Ru("Otmena")
  String cancel();
  
  @En("Are you sure you want to {0}?")
  @Ru("Vy uvereny chto hotite {0}?")
  String confirmationText(String action);
}

/**
 * A class using the messages.
 */
public class ConfirmationDialogWindow {
  private static final ConfirmationDialog msg = C10N.get(Buttons.class);
  private final JButton okButton = new JButton(msg.ok());
  private final JButton cancelButton = new JButton(msg.cancel());
  private final JButton confirmButton = new JButton(msg.confirmationText("my action"));
  ...
}
```

Interfaces containing messages may extend or compose with other interfaces to allow you to structure
and modularise your code as you see fit. For example:

```java
public interface CalendarWidget extends Buttons{
  @En("Calendar")
  @Ru("Kalendar")
  String widgetTitle();
}
// or if you prefer composition
public interface CalendarWidgetComposed{
  //requires no special annotations
  Buttons buttons();

  @En("Calendar")
  @Ru("Kalendar")
  String widgetTitle();
}

/*
 * Using the above is as you would expect
 */
public class CalendarWidgetWindow{
  private CalndarWidget cal = C10N.get(CalendarWidget.class);
  private JButton okButton = new JButton(cal.ok());

  // OR using composition
  private CalndarWidgetComposed calC = C10N.get(CalendarWidgetComposed.class);
  private JButton okButtonC = new JButton(calC.buttons().ok());
}
```

The concept works for small projects as well as for large ones. If you ever need to turn back to
using the text-based resource bundles you can still do so by using the resource bundle support
feature (link: *work-in-progress*).

### Configuring C10N to use with annotations
--------------------------------------------

Each of the method annotations (such as `@En` and `@Ru`) are predefined to bind to a particular locale. 
C10N contains a predefined set of bindings for each of the language locale constants in the [`java.util.Locale`][LocaleAPI] API.

You can bind your own annotations with `C10N.configure()` method:

```java
/*
 * Annotation must have RUNTIME retention
 * and must declare a `String value()` method
 */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyLanguage {
  String value();
}

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Default {
  String value();
}


public static void main(String[] args){
  /*
   * put this code before you access your c10n messages
   */
  C10N.configure(new C10NConfigBase(){
    @Override
    public void configure() {
      bindAnnotation(MyLanguage.class).toLocale(new Locale("my","locale"));
      // fallback to this annotation if no better match found
      bindAnnotation(Default.class);
    }
  }
}
```
*Note:* Locale search algorithm is the same as the one for [Java resource bundles][JavaResourceBundles].

<a name="wiki-c10n-using-bundles"/>
Storing translations in resource bundles
----------------------------------------

*This part of the API is not yet decided, please bear with me for a bit.*

Customising C10N behaviour
--------------------------

Various parts the message translation process can be customised:

### Dynamically changing the locale
-----------------------------------

By default the locale is retrieved using [`Locale#getDefault()`][LocaleGetDefault] method.
You can change the locale by using the respective `Locale#setLocale(Locale)` method. This will
have immediate effect.

Alternatively you can inject a custom locale provision logic, by implementing the `LocaleProvider`
interface and configuring it as follows:

```java
C10N.configure(new C10NConfigBase(){
  @Override
  public void configure(){
    bindLocaleProvider(new LocaleProvder(){
      @Override
      public Locale getLocale(){
        //your custom logic goes here ...
        return myGuiSettings().getUserSpecifiedLocale();
      }
    });
  }
}
```
Change in the locale returned by `getLocale()` method will have immediate effect, therefore
any consequent calls to c10n-interfaces will return messages bound to the new locale.


  [LocaleAPI]: http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html "java.util.Locale API JDK6"
  [LocaleGetDefault]: http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html#getDefault() "java.util.Locale#getDefault() method API JDK6"
  [JavaResourceBundles]: http://docs.oracle.com/javase/tutorial/i18n/resbundle/concept.html "How a ResourceBundle is Related to a Locale"