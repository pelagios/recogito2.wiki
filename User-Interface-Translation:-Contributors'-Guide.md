The Recogito user interface is available in different languages. Translations are based on __language resource files__. These are lists of labels that Recogito inserts into UI components, according to users' browser settings.

When adding support for a new language, we usually create template files, pre-filled with the English labels, and then start to translate them. __If you want to help__ add support for a new translation, or fill gaps in an existing one, contributing via GitHub is easy!

* [Fork](https://help.github.com/articles/fork-a-repo/) the recogito2 code repository to your GitHub account.
* Add or edit language resource files in your fork
* [Issue a pull request](https://help.github.com/articles/creating-a-pull-request/), so we can merge your additions back into the main repository.

Recogito is under active development. As we extend functionality, new user interface components get added. So even if there's nothing to do in the language(s) of your choice at the moment, there might be later. We greatly appreciate any contribution, no matter how large or small.

### UI labels for server-rendered page components

Language resource files reside in two different different areas. That's due to a technical distinction between server-generated pages and client-side code, which require different translation mechanisms. The labels related to server-generated pages reside in a single resource file per language.

|Language  |Resource File | Status |
|----------|--------------|--------|
|Dutch|[conf/messages.nl](https://github.com/pelagios/recogito2/blob/master/conf/messages.nl)|minor gaps only|
|Farsi|[conf/messages.fa](https://github.com/pelagios/recogito2/blob/master/conf/messages.fa)|minor gaps only|
|French|[conf/messages.fr](https://github.com/pelagios/recogito2/blob/master/conf/messages.fr)|minor gaps only|
|German|[conf/messages.de](https://github.com/pelagios/recogito2/blob/master/conf/messages.de)|minor gaps only|
|Greek|[conf/messages.el](https://github.com/pelagios/recogito2/blob/master/conf/messages.el)|minor gaps only|
|Hebrew|[conf/messages.he](https://github.com/pelagios/recogito2/blob/master/conf/messages.he)|in progress|
|Italian|[conf/messages.it](https://github.com/pelagios/recogito2/blob/master/conf/messages.it)|minor gaps only|
|Japanese|[conf/messages.ja](https://github.com/pelagios/recogito2/blob/master/conf/messages.it)|minor gaps only|
|Spanish|[conf/messages.es](https://github.com/pelagios/recogito2/blob/master/conf/messages.es)|in progress|
|Turkish|[conf/messages.tr](https://github.com/pelagios/recogito2/blob/master/conf/messages.tr)|in progress|

### UI labels for client-side widgets

Labels for client-side widgets are organized in a different way, according to the component hierarchy of the user interface.

- The root folder for client-side language resource files is [app/assets/javascripts/common/i18n](https://github.com/pelagios/recogito2/tree/master/app/assets/javascripts/common/i18n)
- Within that folder you will find (nested) subfolders corresponding to Recogito's UI different areas. E.g. the folder [document/annotation/nls](https://github.com/pelagios/recogito2/tree/master/app/assets/javascripts/common/i18n/document/annotation/nls) for the annotation area.
- The [nls](https://github.com/pelagios/recogito2/tree/master/app/assets/javascripts/common/i18n/document/annotation/nls) folder is (by convention of the localization framework we are using) the folder for the language resources. It contains:
  - One default (English) language resource file per component, e.g. [editor.js](https://github.com/pelagios/recogito2/blob/master/app/assets/javascripts/common/i18n/document/annotation/nls/editor.js)
  - One subfolders for each language, named by ISO language code, e.g. [de](https://github.com/pelagios/recogito2/tree/master/app/assets/javascripts/common/i18n/document/annotation/nls/de), [fa](https://github.com/pelagios/recogito2/tree/master/app/assets/javascripts/common/i18n/document/annotation/nls/de), etc.
- Within each language subfolder, you will find a similar file structure as on the level above, but for the corresponding language.

Example file structure below:

```
- app/assets/javascripts/common/i18n/document/annotation/nls
   - /de
      - editor.js # German labels
   - /fa
      - editor.js # Farsi labels
   - /fr
      - editor.js # French labels

   - editor.js    # Default English labels for the annotation editor component
```

|Language  | Status |
|----------|--------|
|Dutch|in progress|
|Farsi|in progress|
|French|in progress|
|German|in progress|
|Greek|untranslated|
|Hebrew|untranslated|
|Italian|in progress|
|Japanese|untranslated|
|Spanish|untranslated|
|Turkish|untranslated|
