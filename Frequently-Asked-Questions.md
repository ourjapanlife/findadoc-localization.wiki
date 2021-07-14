# What are localization files?

Localization files help website software know which text to put in the page. When the user selects a locale (e.g. clicks on 日本語 on the website), the code does the following actions:

1. Saves data of the users preferred language choice 'ja'
2. looks up the file with Japanese 

## What is JSON?

**JSON** stands for **Java Script Object Notation**

Read more here: https://en.wikipedia.org/wiki/JSON



## How are they named?

Inside the `locales` directory, you may see files with strange names like `ja.json`. This indicates the *Japanese Locale* and the file format is JSON. But why is it `ja` and not `jp`? This is because we are using *locale codes* rather than *country codes.* We use an international standard called [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). This makes it easy to interface with other software systems and create a common understanding around the world.


# How can I edit the localization files?

1. You can edit them directly in GitHub using the process described in the README
2. You can use a text editor of your choice, such as [Atom](https://atom.io/). Please do not use Rich Text editors like Notepad or Word. 

## How should I create a new file?

TODO
