The Recogito user interface is available in different languages. Translations are based on __language resource files__. These are lists of labels that Recogito inserts into UI components, according to users' browser settings. 

When adding support for a new language, we usually create template files, pre-filled with the English labels, and then start to translate them. __If you want to help__ add support for a new translation, or fill gaps in an existing one, contributing via GitHub is easy!

* [Fork](https://help.github.com/articles/fork-a-repo/) the recogito2 code repository to your GitHub account.
* Add or edit language resource files in your fork
* [Issue a pull request](https://help.github.com/articles/creating-a-pull-request/), so we can merge your additions back into the main repository.

Language resource files reside in two different different areas. (That's due to a technical distinction between server-generated pages and client-side code, which require different translation mechanisms.)

### UI labels for server-rendered page components

|Language  |Resource File | Status |
|----------|--------------|--------|
|Dutch     |[conf/messages.nl](https://github.com/pelagios/recogito2/blob/master/conf/messages.nl)| pretty complete, only minor gaps should arise as we extent the UI over time, adding new labels |


- [Farsi](https://github.com/pelagios/recogito2/blob/master/conf/messages.fa)
- [French](https://github.com/pelagios/recogito2/blob/master/conf/messages.fr)
- [German](https://github.com/pelagios/recogito2/blob/master/conf/messages.de)
- [Greek](https://github.com/pelagios/recogito2/blob/master/conf/messages.el)
- [Hebrew](https://github.com/pelagios/recogito2/blob/master/conf/messages.he)
- [Italia](https://github.com/pelagios/recogito2/blob/master/conf/messages.it)
- [Spanish](https://github.com/pelagios/recogito2/blob/master/conf/messages.es)
- [Turkish](https://github.com/pelagios/recogito2/blob/master/conf/messages.tr)

### UI labels for (client-side) widgets

[...todo...]