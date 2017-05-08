# The Process
The most difficult decision to make about the Welcome screen is which screen should be the MainActivity. The Welcome Screen or the Input (Receipt) Screen.
It was finally decided that the Input Screen will be the MainActivity.

Which mean we need to ability to check if we need to display the MainActivity, based on user preference, and if yes, a way to trigger the Welcome screen and return to the MainActivity after.

Achieving this was actually quite tricky. We need to make sure that we satisfy the consider and satisfy the following requirements:
* Set display welcome screen preference
* Check preference before triggering welcome screen.
* What/how we return to the MainActivity
* The Welcome screen is not displayed the next time we return to the Main Activity.

## Preferences
Setting up and allowing user to change the preferences will be described in the [[Settings Activity|Settings Activity]].
We will describe how it is accessed here.

To assess the values of the settings, we use the preference manager:
```java
    SharedPreferences sharedPreferences = PreferenceManager.getDefaultSharedPreferences(this);
    boolean checkBoxValue = sharedPreferences.getBoolean("pref_display_welcome", true);
```
Once we retrieved the value, we can then setup the value for the Welcome screen to display.

Setting up of the Activity is all done within the Override function onCreate().

We save the preference values before we return the the MainActivity, and 'quit' the WelcomeActivity, also using the Preference Manager Editor:
```java
    SharedPreferences.Editor editor = sharedPreferences.edit();
    editor.putBoolean(key, value);
    editor.apply();
```
where, the _key_ is the string we use to reference the preference value, and _value_ is the value we want to save.
