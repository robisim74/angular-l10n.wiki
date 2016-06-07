> You need to localize dates and numbers, but no messages.

Add in the route component in order to access the data of location from anywhere in the application:
```TypeScript
import {LocaleService} from 'angular2localization/angular2localization';

@Component({
    selector: 'app-component',
    ...
    providers: [LocaleService] // Inherited by all descendants.
})

export class AppComponent {

    constructor(public locale: LocaleService) {

        // Required: default language (ISO 639 two-letter or three-letter code) and country (ISO 3166 two-letter, uppercase code).
        this.locale.definePreferredLocale('en', 'US');

        // Optional: default currency (ISO 4217 three-letter code).
        this.locale.definePreferredCurrency('USD');

    }

}
```
Read more [Defining default locale](Defining-default-locale).