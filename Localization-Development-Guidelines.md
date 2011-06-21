## Users
The user only sees one single thing: an option in simpleserver.properties. There is no folder, everything is hidden in the jar itself.

This approach obviously leeds to minimal distractions for users.

## Translators
Translators download a simple tool which automatically builds the localization file for him. The file can be put into a folder "localization" (which doesn't exist yet) and name it "en.json" (where "en" obviously is the respective language code). The file is in JSON format with a single dictionary with all the translation pairs inside (if you know a better format just tell us). If a localization is complete the translator can just leave it in the folder or choose to get in touch with us. In latter case we add him to the localization repo where he can release his translation.

## Updating
After the codebase gets updated there are missing translations. The translators simply run the previously mentioned script again to add the new keys to their file and translate everything. When they're done they commit their changes. We'll include the translations in a second release shortly after the original release.

## Developing
Developing shouldn't be slowed down by localization, therefore we need some simple tools:

 * A static method `String t(String default, String ... args)`
 * Methods used very often should have a second localized version (e.g. `sendMessage`)

## How it works
The class Translation (or whatever) is singleton and has no language defined. It implements the `t` method which at the beginning just returns the string passed to it. When the Server class  successfully loaded the options it sets the language of the Translation object. It then looks for the file "<language>.lang" in the external and internal localization folder and loads its contents.

Each time a new version is released our IRC bot Herobrine creates the "template.lang" file from the newest source code. This file is used by the tool mentioned earlier. He also includes the localization repo in the build so everyone gets the latest translations. This way there won't be any translation files in the main repo.