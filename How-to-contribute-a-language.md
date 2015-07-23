Wanna translate EpicWorship into your own language? **Lovely!!!**

In vigorous compliance to "convention over configuration" and making EpicWorship globally friendly, we have a language system in EpicWorship that makes it easy for natives of a certain locale to automatically use EpicWorship in their native language without having to "configure" a language before-hand or download "language packs".

Custom Bible translations are a different thing altogether. For the most part, most bible translations can be found on [opensong.org](http://opensong.org/pages/downloads.html) and added from the bible dialog. But if you need more than that list, see [here](https://github.com/esific/epicworship/wiki/Adding-bible-translations) for information about bible translations. Now on to locale language translations...

### Here's how to add a new Locale & Translation for EpicWorship

1. Create/Log into your GitHub Account.
2. Determine the 2-letter [language code](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and 2-letter [country code](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of your intended translation. E.g. pt = Portuguese and BR = Brazil.
3. Duplicate any of the property files in [this location](https://github.com/esific/epicworship/tree/master/src/main/resources/i18n) https://github.com/esific/epicworship/tree/master/src/main/resources/i18n with the naming convention "Bundle_[language code]_[country code]. E.g: Bundle_pt_BR.properties. Essentially, this makes it so that anyone who uses EpicWorship from Brazil will default to Portugese on start-up. They can always change this later after launch.
4. You can then translate those properties in your file.
5. When done, push/send a pull request and we'll add your new translation into the master branch for the next Release!
