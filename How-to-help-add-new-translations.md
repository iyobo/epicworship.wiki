# How to help add new translations
Wanna have EpicWorship in your own language? **Awesome!!!**
In vigorous compliance to "convention over configuration", we have a language system in EpicWorship that makes it easy for natives of a certain locale to automatically use EpicWorship in their native language without having to "configure" a language before-hand.

### Here's how to add a new Locale & Translation

1. Create a GitHub Account if you don't have one already.
2. Determine the 2-letter [language code](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and 2-letter [country code](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of this translation.
* e.g. pt = Portuguese and BR = Brazil.
3. Duplicate any of the property files in [this location](https://github.com/esific/epicworship/tree/master/src/main/resources/i18n) https://github.com/esific/epicworship/tree/master/src/main/resources/i18n with the naming convention "Bundle_[language code]_[country code]: 
* e.g: Bundle_pt_BR.properties. Essentially, this makes it so that anyone who uses EpicWorship from Brazil will default to Portugese on start-up. They can always change this later after launch.
4. You can then translate those properties in your file.
5. When done, push/send a pull request and we'll add that into the master branch for the next Release!

Thanks for being awesome.