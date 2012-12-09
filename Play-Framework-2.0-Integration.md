Integrating C10N with Play Framework 2.0
========================================

A example of integrating c10n with [Play Framework 2.0][playframework-hp] with support for dynamically changing locale.

## Step 1: Add c10n dependency to Build.scala

```scala
object ApplicationBuild extends Build {
    // ...

    val appDependencies = Seq(
      // Add c10n dependency
      "c10n" % "c10n-core" % "1.0"
    )
    
    val main = PlayProject(appName, appVersion, appDependencies, mainLang = JAVA).settings(
      // Add c10n repository
      resolvers += "C10N" at "https://raw.github.com/rodionmoiseev/c10n/master/c10n-mvn-repo/releases"
      // ...
    )
}
```

## Step 2: Configure c10n at Application Startup

In your application global settings initialize c10n. If you don't have global settings object [set one up first][playframework-global-settings].

```java
import c10n.*;

public class Global extends GlobalSettings {
     //...

    /**
     * {@inheritDoc}
     */
    @Override
    public void onStart(Application app) {
        //...
        initializeC10N();
    }

    /**
     * Set up c10n
     */
    public static void initializeC10N() {
        C10N.configure(new C10NConfigBase() {
            @Override
            protected void configure() {
                //... your custom c10n configuration ...

                //Tell Play to use our custom LocaleProvider
                setLocaleProvider(new PlayLocaleProvider());
            }
        });
    }
}
```

## Step 3: Create Your Locale Provider

An example of how you can dynamically switch to the best possible language, using the [[LocaleProvider|overview#wiki-c10n-locale-provider]].

For illustration purposes, the example assumes that your application contains a language selection box,
which, on change, will set the `"C10NLocale"` session attribute to one of the languages supported by 
`Locale` object (see [`Locale(String lang)`][jdk6-locale-constr]).

```java
import java.util.Locale;
import play.i18n.Lang;
import c10n.LocaleProvider;
import controllers.*;

public class PlayLocaleProvider implements LocaleProvider {
    @Override
    public Locale getLocale() {
        String language = null;

        try {
            //Retrieve the language set in the GUI
            language = MyAppController.session().get("C10NLocale");
        } catch (RuntimeException e) {
            //Handle [RuntimeException: There is no HTTP Context available from here.]
            //Since there is no context available, 
            //try to use http header to choose best locale
            Locale best = Lang.preferred(Lang.availables()).toLocale();
            if (best != null) {
                return best;
            }
        }
        if (language == null) {
            //If no preferred language could be determined.
            //Just fallback to some default locale of your choice
            return Locale.ENGLISH;
        }
        return new Locale(language)
    }
}
```

## Step 4: Use C10N in Controllers and Views

Using c10n interfaces from controllers works as one would expect, for instance:

```java
public class MyController extends Controller {
  private static final MyMessages msg = C10N.get(MyMessages.class);

  public static Result c10nExample() {
    return ok(msg.sayHello());
  }
}
```

To use c10n interfaces from view, you can pass the c10n interface to the
view as an argument:

```java
public class MyController extends Controller {
  public static Result c10nExample() {
    return ok(index.render(C10N.get(MyMessages.class)));
  }
}  
```

... and then reference it from the view:

```scala
@(msg: MyMessages)

<h1>
 @msg.sayHello
</h1>
```

Or create and use the c10n interface instance directly in the template:

```scala
@import c10n._

<h1>
 @C10N.get(classOf[MyMessages]).sayHello
</h1>
```

See also: [[ Scala Integration | Scala-Integration ]]

 [playframework-hp]: http://www.playframework.org/ "Play Framework 2.0"
 [playframework-global-settings]: https://github.com/playframework/Play20/wiki/JavaGlobal "Play Framework 2.0 Global Application Settings"
 [jdk6-locale-constr]: http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html#Locale(java.lang.String) "JDK6 Locale(String language) constructor API"