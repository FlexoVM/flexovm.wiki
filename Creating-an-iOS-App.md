First you have to build FlexoVM according to [[Hacking on FlexoVM]] or download a distribution bundle from the download section (does not exist yet). It should be a file like `flexovm-1.8.0-SNAPSHOT.tar.gz`. Unpack and set the environment variable $FLEXOVM_HOME to this directory.

Then, in a new directory, let's create a new file called `MainApplication.java`:
```java
import org.robovm.apple.coregraphics.*;
import org.robovm.apple.foundation.*;
import org.robovm.apple.uikit.*;

public class MainApplication extends UIApplicationDelegateAdapter {
    UIViewController myViewController;

    @Override
    public boolean didFinishLaunching(UIApplication application,
                                      UIApplicationLaunchOptions launchOptions) {

        if (myViewController == null) {
            myViewController = new MyViewController();
        }

        UINavigationController navigationController = new UINavigationController();
        navigationController.pushViewController(myViewController, true);

        CGRect bounds = new CGRect(0, 0, UIScreen.getMainScreen().getCurrentMode().getSize().getWidth(),
                UIScreen.getMainScreen().getCurrentMode().getSize().getHeight());


        UIWindow window = new UIWindow(bounds);
        window.setBackgroundColor(UIColor.white());
        window.makeKeyAndVisible();

        /* show everything */
        window.setRootViewController(navigationController);
        window.makeKeyAndVisible();

        return true;
    }


    /* Main entry point */
    public static void main(String[] args) {
        NSAutoreleasePool pool = new NSAutoreleasePool();
        UIApplication.main(args, null, MainApplication.class);
        pool.close();
    }
}
```

Also create the following new file `MyViewController.java`:
```java
import org.robovm.apple.coregraphics.*;
import org.robovm.apple.foundation.*;
import org.robovm.apple.uikit.*;

public class MyViewController extends UIViewController {

    private int clickCount = 0;

    @Override
    public void viewDidLoad() {

        final UIButton button = UIButton.create(UIButtonType.RoundedRect);
        button.setFrame(new CGRect(115.0f, 121.0f, 91.0f, 37.0f));
        button.setTitle("Click me!", UIControlState.Normal);

        button.addOnTouchUpInsideListener(new UIControl.OnTouchUpInsideListener() {
            @Override
            public void onTouchUpInside(UIControl control, UIEvent event) {
                button.setTitle("Click #" + (++clickCount), UIControlState.Normal);
            }
        });
       getView().addSubview(button );
    }
}
```

Then we have to compile these java files into java class files with the following command:
```bash
$ mkdir classes
$ javac -cp $FLEXOVM_HOME/lib/flexovm-rt.jar:$FLEXOVM_HOME/lib/flexovm-objc.jar:$FLEXOVM_HOME/lib/flexovm-cocoatouch.jar -d classes/ MainApplication.java MyViewController.java
```

Now we can compile the Java class files into a native iOS binary and run it in the iOS simulator with the following command:
```bash
$ $FLEXOVM_HOME/bin/flexovm -verbose -arch x86 -os ios -cp $FLEXOVM_HOME/lib/flexovm-objc.jar:$FLEXOVM_HOME/lib/flexovm-cocoatouch.jar:classes/ -run MainApplication
```