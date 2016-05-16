Now this library uses pure pipes. To know the advantages over impure pipes, please see [here](https://angular.io/docs/ts/latest/guide/pipes.html). 

### Messages
```
expression | translate:lang
```
where `expression` is a string key that indicates the message to translate and `lang` is the language code for the `LocalizationService`.

For example, to get the translation, add in the template:
```Html
{{ 'TITLE' | translate:lang }}
```
and include in the component:
```TypeScript
import {LocalizationService, TranslatePipe} from 'angular2localization/angular2localization';

@Component({
    ...
    pipes: [TranslatePipe]
})

export class AppComponent {

    constructor(public localization: LocalizationService) {
        ...
    }

    // Gets the language code for the LocalizationService.
    get lang(): string {

        return this.localization.languageCode;
     
    }

}
```
With Angular 2 `I18nSelectPipe` that displays the string that matches the current value:
```Html
{{ expression | i18nSelect:mapping | translate:lang }}
```
With Angular 2 `I18nPluralPipe` that pluralizes the value properly:
```Html
{{ expression | i18nPlural:mapping | translate:lang }}
```
`LocalizationService` also has the following methods to get the translation directly into components:
* `translate(key: string): string`
* `translateAsync(key: string): Observable<string>`

For more information see the internal documentation.

### Dates
```
expression | localedate[:defaultLocale[:format]]
```
where `expression` is a date object or a number (milliseconds since UTC epoch), `defaultLocale` is the default locale and `format` indicates which date/time components to include. See Angular 2 `DatePipe` for further information.

For example, to get the local date, add in the template:
```Html
{{ today | localedate:defaultLocale:'fullDate' }}
```
and include in the component:
```TypeScript
import {LocalizationService, LocaleDatePipe} from 'angular2localization/angular2localization';

@Component({
    ...
    pipes: [LocaleDatePipe]
})

export class AppComponent {

    constructor(public locale: LocaleService) {
        ...
    }

    // Gets the default locale.
    get defaultLocale(): string {

        return this.locale.getDefaultLocale();

    }

}
```

### Numbers
#### Decimals
```
expression | localedecimal[:defaultLocale:[digitInfo]]
```
where `expression` is a number, `defaultLocale` is the default locale and `digitInfo` has the following format: `{minIntegerDigits}.{minFractionDigits}-{maxFractionDigits}`. See Angular 2 `DecimalPipe` for further information.

For example, to get the local decimal, add in the template:
```Html
{{ pi | localedecimal:defaultLocale:'1.5-5' }}
```
and include `LocaleDecimalPipe` and `get defaultLocale()` in the component.
#### Percentages
```
expression | localepercent[:defaultLocale:[digitInfo]]
```
For example, to get the local percentage, add in the template:
```Html
{{ a | localepercent:defaultLocale:'1.1-1' }}
```
and include `LocalePercentPipe` and `get defaultLocale()` in the component.
#### Currencies
```
expression | localecurrency[:defaultLocale[:currency[:symbolDisplay[:digitInfo]]]]
```
where `currency` is the current currency and `symbolDisplay` is a boolean indicating whether to use the currency symbol (e.g. $) or the currency code (e.g. USD) in the output. 

For example, to get the local currency, add in the template:
```Html
{{ b | localecurrency:defaultLocale:currency:true:'1.2-2' }}
```
and include `LocaleCurrencyPipe`, `get defaultLocale()` and `get currency()` in the component:
```TypeScript
// Gets the current currency.
get currency(): string {

    return this.locale.getCurrentCurrency();
   
}
```

### Quick use
If you want, you can avoid including `get lang()`, `get defaultLocale()` or `get currency()` by extending the `Locale` superclass in components:
```TypeScript
import {Locale, LocaleService, LocalizationService} from 'angular2localization/angular2localization';
...
export class AppComponent extends Locale {

    constructor(public locale: LocaleService, public localization: LocalizationService) {
        super(locale, localization);
        ...
    }

} 
```

### List
Now you can localize a list simply. For example:
```Html
<md-card *ngFor="let item of DATA">
    <md-card-title>{{ item.name }}</md-card-title>
    <md-card-content>
        <md-list>
            <md-list-item>
                <h3 md-line>{{ item.position | translate:lang }}</h3>
                <p md-line>{{ item.salary | localecurrency:defaultLocale:currency:true:'1.0-0' }}</p>
                <p md-line>{{ item.startDate | localedate:defaultLocale:'mediumDate' }}</p>
            </md-list-item>
        </md-list>
    </md-card-content>
</md-card>
```
#### Sorting & search
`LocalizationService` has the following methods for sorting and filtering by locales:
* `sort(list: Array<any>, keyName: any, order?: string, extension?: string, options?: any): Array<any>`
* `sortAsync(list: Array<any>, keyName: any, order?: string, extension?: string, options?: any): Observable<Array<any>>`
* `search(s: string, list: Array<any>, keyNames: any[], options: any = { usage: 'search' }): Array<any>`
* `searchAsync(s: string, list: Array<any>, keyNames: any[], options: any = { usage: 'search' }): Observable<any>`

For more information see the internal documentation and [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Collator).

*N.B. This feature is not supported by all browsers, even with the use of `Intl.js`.*