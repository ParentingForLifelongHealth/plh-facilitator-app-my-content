# plh-facilitator-app-my-content
This package contains data used in the Malaysian PLH facilitator version of the app

Linked directly to PLH facilitator https://github.com/IDEMSInternational/plh-facilitator-app-content

## App Preview
Testing: https://plh-facilitator-my-uat.web.app/

Release: https://plh-facilitator-my1.web.app/

## Privacy policy
Hosted by IDEMS: [English](https://www.idems.international/apps-plh-facilitator-my-privacy-gb-en/) · [Malay](https://www.idems.international/apps-plh-facilitator-my-privacy-my-ms/)

## Syncing data updates
Data can be syncd from corresponding google drive folders via the script
```
yarn scripts app-data-sync
```

## Translations
Files for translation, and compiled translation strings are automatically generated during sync scripts.

Any strings for use in translations should be placed in the `./translations_source/from_translators` folder named in the format `{filename}.{langCode}.json`

The final output of translation strings can be found in the `./translations/strings` folder.

References to these strings are stored in individual data files, so that the app can quickly know what rows have text available for translation and which languages currently have existing translations
