**This page describes a feature not present in the latest release!**

Every message SimpleServer sends through chat, logs or the console can be localized (i.e. translated) in any language.

### Currently available languages
* English (en)
* German (de)
* Swedish (sv)

## Changing the language
The preferred language can be set in the *simpleserver.properties* file with the `serverLanguage` option. Use the language codes listed above (e.g. `en`).

## Translating
SimpleServer is open and can be translated by anyone.
We encourage you to contact us if you are willing to add a new language or work on an abandoned one.

### Requirements
* You should read and understand english fluently.
* You obviously need a good knowledge of the language you want to translate to. Only using Google translate is **not** OK ;)
* You should be willing to learn the very basics of [git](http://en.wikipedia.org/wiki/Git_(software\)).

### Contact us
* Talk with us on IRC: irc.euirc.net#SimpleServer ([mibbit](http://www.mibbit.com/?server=irc.euirc.net&channel=%23SimpleServer))
* Send us a [private message](https://github.com/inbox/new/sadimusi)
* Write in our [forum thread](http://www.minecraftforum.net/topic/309373-software-simpleserver-wrapper-813-166/)

### Setting up your workspace
* Create a free github account [here](https://github.com/signup/free) (if you don't have one already).
* Set up git on your computer. There are good tutorials in the github [help pages](http://help.github.com/mac-set-up-git/).
* [[Install SimpleServer|Installation]]
* Clone the [localization repository](https://github.com/SimpleServer/Localization) into your SimpleServer folder. To do that simply navigate to said folder using [cd](http://en.wikipedia.org/wiki/Cd_(command\)) and then execute <br>
```
git clone git@github.com:SimpleServer/Localization.git
```
* Rename the newly created folder *Localization* to *translations*

### Add a new language
* Locate a file called *template.json* in your *translations* folder
* Copy this file and rename it to *&lt;language code.json&gt;* where &lt;language code&gt; is the two-letter code of your language according to [ISO 639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)

### Editing a language file
The language files contain a [JSON](http://www.json.org/) formatted dictionary where the keys are the original english messages and the value is the translated version.

Each line looks like this:
```
"english" : "translated",
```

In order to translate a message simply change the right part to the specific translation.

### Special message components
You will often encounter `%s` or other letters preceded by a `%` symbol. These are [placeholders](http://download.oracle.com/javase/6/docs/api/java/util/Formatter.html) for variable game information which will be inserted at the specified locations. Translations must have exactly the same number and order of these symbols!

If a message contains a quote character (`"`) it must be preceded by a backslash (`\`) to comply with the [JSON](http://www.json.org/) format.

### Submitting
The translations are submitted via [git](http://en.wikipedia.org/wiki/Git_(software\)). Navigate your git console into the *translations* folder inside you SimpleServer folder (using [cd](http://en.wikipedia.org/wiki/Cd_(command\)) again). Execute the following commands:
```
git pull origin master
git push origin master
```

### Updates
Whenever SimpleServer gets updated there will be new untranslated messages. These get added to the translation files automatically, you just have to translate them. To get them use the `git pull origin master` command again. The new messages are at the very bottom of the file.