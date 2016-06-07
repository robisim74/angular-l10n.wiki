> You need to translate messages, dates and numbers.

Unlike what said for messages in the [Second scenario](Second-scenario), use the following code in the body of constructor of the route component:
```TypeScript
// Adds a new language (ISO 639 two-letter or three-letter code).
this.locale.addLanguage('en');
// Add a new language here.

// Required: default language, country (ISO 3166 two-letter, uppercase code) and expiry (No days). If the expiry is omitted, the cookie becomes a session cookie.
this.locale.definePreferredLocale('en', 'US', 30);

// Optional: default currency (ISO 4217 three-letter code).
this.locale.definePreferredCurrency('USD');
```

### Changing locale and currency
To change locale at runtime, call the following methods:
```TypeScript
this.locale.setCurrentLocale(language, country);
this.localization.updateTranslation(); // Need to update the translation.
```
where `language` is the two-letter or three-letter code of the new language (ISO 639) and `country` is the two-letter, uppercase code of the new country (ISO 3166).

To change currency at runtime, call the following method:
```TypeScript
this.locale.setCurrentCurrency(currency);
```
where `currency` is the three-letter code of the new currency (ISO 4217).

Read more [Defining default locale](Defining-default-locale).