### Translation portal
https://crowdin.com/project/kittensgame

### General translation guide

Select language:
<img width="858" alt="image" src="https://github.com/nuclear-unicorn/kittensgame/assets/621312/7fc69e7b-f5d8-499a-8613-da19206bd12e">

Select en.json master file:
<img width="1112" alt="image" src="https://github.com/nuclear-unicorn/kittensgame/assets/621312/1266034b-f470-4d6a-83c6-87283103aaaf">

Select red (untranslated) string on the left and type the translation in the text area:
<img width="1098" alt="image" src="https://github.com/nuclear-unicorn/kittensgame/assets/621312/a63a341d-8e9a-4f3f-b4f4-ef4ad691e518">


### Branches and flow


#### master

https://github.com/nuclear-unicorn/kittensgame/blob/master/res/i18n/en.json is a master file and a single source of truth for i18n.

#### [translation/l10n](https://github.com/nuclear-unicorn/kittensgame/tree/translation/l10n)

master->translation/l10n is a manual merge that is performed occasionally. This is what crowdin uses as data for translation.

[translation/l10n 's en.json](https://github.com/nuclear-unicorn/kittensgame/blob/translation/l10n/res/i18n/en.json) is used to automatically generate a list of strings: https://crowdin.com/project/kittensgame/sources/strings

If the original string is altered or removed, all derived translations would be invalidated:

<img width="974" alt="image" src="https://github.com/nuclear-unicorn/kittensgame/assets/621312/faea0f79-f038-401a-b2cd-87fd87dfe56f">

#### [l10n_translation/l10n](https://github.com/nuclear-unicorn/kittensgame/tree/l10n_translation/l10n)

This is a _utility_ branch that contains translated strings from crowdin. There is an automated PR to merge stuff back to translation/l10n:
https://github.com/nuclear-unicorn/kittensgame/pull/2

#### flow summary

* [beta/alpha] -> master
* master -> translation/l10n 
* l10n_translation/l10n -> translation/l10n
* translation/l10n -> master
