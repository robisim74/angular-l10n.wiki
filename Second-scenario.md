> You only need to translate messages.

Add in the route component in order to access the data of location from anywhere in the application:
```TypeScript
import {LocaleService, LocalizationService} from 'angular2localization/angular2localization';

@Component({
    selector: 'app-component',
    ...
    providers: [LocaleService, LocalizationService] // Inherited by all descendants.
})

export class AppComponent {

    constructor(public locale: LocaleService, public localization: LocalizationService) {

        // Adds a new language (ISO 639 two-letter or three-letter code).
        this.locale.addLanguage('en');
        // Add a new language here.

        // Required: default language and expiry (No days). If the expiry is omitted, the cookie becomes a session cookie.
        this.locale.definePreferredLanguage('en', 30);

    }

}
```
Also add in the main:
```TypeScript
bootstrap(AppComponent, [HTTP_PROVIDERS]);
```

### Direct loading
To initialize `LocalizationService` for the direct loading, add the following code in the body of constructor of the route component:
```TypeScript
var translationEN = {
     TITLE: 'Angular 2 Localization',
     CHANGE_LANGUAGE: 'Change language',
     ...
}
// Add a new translation here.
 
// Required: adds a new translation with the given language code.
this.localization.addTranslation('en', translationEN);
// Add a new translation with the given language code here.
this.localization.updateTranslation(); // Need to update the translation.
```

### Asynchronous loading
Alternatively, to initialize `LocalizationService` for the asynchronous loading add the following code in the body of constructor of the route component:
```TypeScript
// Required: initializes the translation provider with the given path prefix.
this.localization.translationProvider('./resources/locale-');
this.localization.updateTranslation(); // Need to update the translation.
```
and create the `json` files of the translations such as `locale-en.json`:
```
{
    "TITLE": "Angular 2 Localization",
    "CHANGE_LANGUAGE": "Change language",
    ...
}
```
*N.B. Resource files must be saved in `UTF-8` format.*

### Special characters
You can use quotes inside a string, as long as they don't match the quotes surrounding the string:
```
"It wasn't a dream."
```
Because strings must be written within quotes, use the `\` escape character to insert special characters into the values of the translations:
```
"\"What's happened to me?\" he thought."
```

### Changing language
To change language at runtime, call the following methods:
```TypeScript
this.locale.setCurrentLanguage(language);
this.localization.updateTranslation(); // Need to update the translation.
```
where `language` is the two-letter or three-letter code of the new language (ISO 639).


### Multilanguage views
If you need to show different languages in a single view, you can create child components with new instances of the services. When you initialize `LocaleService`, instead of using `definePreferredLanguage` method (which is used as the default for the app), you must call the `setCurrentLanguage` method:
```TypeScript
@Component({
    selector: 'child-component',
    ...
    providers: [LocaleService, LocalizationService] // Inherited by all descendants.
})

export class ChildComponent {

    constructor(public locale: LocaleService, public localization: LocalizationService) {
        
        // Adds a new language (ISO 639 two-letter or three-letter code).
        this.locale.addLanguage('ar');

        this.locale.setCurrentLanguage('ar');

        // Initializes LocalizationService.
        ...

    }

}
```