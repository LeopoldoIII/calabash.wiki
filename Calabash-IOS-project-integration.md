# To integrate calabash into your `iOS app` follow this steps 

## Prerequisites 

Ruby installed with `RVM` preferably

Execute the following commands directly in your iOS project path 

```
gem install calabash-cucumber
``` 
You will see the following output 

```
Successfully installed calabash-cucumber-0.21.10
Parsing documentation for calabash-cucumber-0.21.10
Installing ri documentation for calabash-cucumber-0.21.10
Done installing documentation for calabash-cucumber after 0 seconds
1 gem installed
```

Then 

``` 
calabash-ios setup 
``` 

You will see the following output 

```
Checking if Xcode is running...
Detected running Xcode. You may need to restart Xcode after setup.
Found Project: MJTransitionEffect

----------Info----------
caution: excluded filename not matched:  __MACOSX/*
caution: excluded filename not matched:  calabash.framework/.DS_Store
---------------------------

----------Info----------
Setting up project file for calabash-ios.
---------------------------

----------Info----------
Making backup of project file: 
/Users/projects/MJTransitionEffect/MJTransitionEffect.xcodeproj/project.pbxproj
Saved as 
/Users/projects/MJTransitionEffect/MJTransitionEffect.xcodeproj/project.pbxproj.bak
---------------------------
Duplicating target: MJTransitionEffect to new target: MJTransitionEffect-cal
Adding CFNetwork.framework to target MJTransitionEffect-cal
Adding calabash.framework to target MJTransitionEffect-cal
Adding Other Linker options to target MJTransitionEffect-cal

----------Setup done----------
Please validate by running the -cal target
from Xcode.
When starting the iOS Simulator using the
new -cal target, you should see:

  "Started LPHTTP server on port 37265"

in the application log in Xcode.


After validating, you can generate a features folder:
Go to your project (the dir containing the .xcodeproj file).
Then run calabash-ios gen
(if you don't already have a features folder).
---------------------------
```
