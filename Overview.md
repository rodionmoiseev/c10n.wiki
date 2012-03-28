C10N Usage Overview
===================

With c10n, there are two ways to manage translated messages:

1. Store all your translations in source code using annotated interfaces
2. Store translations in Java resource bundles, accesed via a special set of interfaces

Unless you really need to use resource bundles, give the annotation-based approach a try. Here's how a typical internationalised programme would look like:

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
  // OR
  private CalndarWidgetComposed calC = C10N.get(CalendarWidgetComposed.class);

  private JButton okButton = new JButton(cal.ok());
  // OR
  private JButton okButtonC = new JButton(calC.buttons().ok());
}
```

The concept works for small projects as well as for large ones. If you ever need to turn back to
using the text-based resource bundles you can still do so by using the resource bundle support
feature (link: *work-in-progress*).
