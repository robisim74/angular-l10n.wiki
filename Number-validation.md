### Validating a number
Directive | Validator | Options | Errors
--------- | --------- | ------- | ------
`LocaleNumberValidator` | `validateLocaleNumber=[digitInfo]` | `[minValue]` `[maxValue]` | `format` or `minValue` or `maxValue`

where `digitInfo` has the following format: `{minIntegerDigits}.{minFractionDigits}-{maxFractionDigits}`, and `minValue` and `maxValue` attributes are optional.

For example, to validate a decimal number, add in the template:
```Html
<md-input validateLocaleNumber="1.2-2" [minValue]="0" [maxValue]="1000" ngControl="decimal"></md-input>
```
or, if you use variables:
```Html
<md-input [validateLocaleNumber]="digits" [minValue]="minValue" [maxValue]="maxValue" ngControl="decimal"></md-input>
```
and include in the component:
```TypeScript
import {LocaleNumberValidator} from 'angular2localization/angular2localization';

@Component({
    ...
    directives: [LocaleNumberValidator]
})
```
#### Parsing a number
When the number is valid, you can get its value by the `Number` static method of `LocaleParser` class:
* `static Number(s: string, defaultLocale: string): number`

#### FormBuilder
If you use `validateLocaleNumber` with `FormBuilder`, you have to invoke the following function:
* `function validateLocaleNumber(locale: LocaleService, digits: string, MIN_VALUE: number = Number.MIN_VALUE, MAX_VALUE: number = Number.MAX_VALUE)`

where `locale` is a reference to `LocaleService`.

### Full example with FormBuilder and NgFormControl
This is the view:
```Html
<form [ngFormModel]="numberForm" (ngSubmit)="onSubmit(numberForm.value)">
    <div>
        <md-input ref-decimal="ngForm" [ngFormControl]="numberForm.controls['decimal']" [(ngModel)]="value"></md-input>

        <div *ngIf="decimal.control.hasError('format')">
            {{ 'NUMBER_IS_INVALID' | translate:lang }}
        </div>
        <div *ngIf="decimal.control.hasError('minValue')">
            {{ 'MIN_VALUE_ERROR' | translate:lang }} {{ minValue | localedecimal:defaultLocale:digits }}
        </div>
        <div *ngIf="decimal.control.hasError('maxValue')">
            {{ 'MAX_VALUE_ERROR' | translate:lang }} {{ maxValue | localedecimal:defaultLocale:digits }}
        </div>
    </div>
    <button type="submit" [disabled]="!decimal.control.valid" md-raised-button>{{ 'SUBMIT' | translate:lang }}</button>
    
    <p>{{ 'NUMBER_VALUE' | translate:lang }} {{ parsedValue }}</p>
</form>
```
and the code of the component is the following:
```TypeScript
// Services.
import {Locale, LocaleService, LocalizationService, LocaleParser} from 'angular2localization/angular2localization';
// Pipes.
import {TranslatePipe} from 'angular2localization/angular2localization';
import {LocaleDecimalPipe} from 'angular2localization/angular2localization';
// Directives.
import {LocaleNumberValidator, validateLocaleNumber} from 'angular2localization/angular2localization';

@Component({
    ...
    pipes: [TranslatePipe, LocaleDecimalPipe],
    directives: [LocaleNumberValidator, ...]
})

export class ValidationComponent extends Locale {

    value: string = "";

    // Options.
    digits: string = "1.2-2";
    minValue: number = -Math.round(Math.random() * 10000) / 100;
    maxValue: number = Math.round(Math.random() * 10000) / 100;

    parsedValue: number = null;

    numberForm: ControlGroup;

    constructor(public locale: LocaleService, public localization: LocalizationService, private fb: FormBuilder) {
        super(locale, localization)

        this.numberForm = fb.group({
            'decimal': ['', validateLocaleNumber(this.locale, this.digits, this.minValue, this.maxValue)]
        });

    }

    onSubmit(value: any) {

        this.parsedValue = LocaleParser.Number(value.decimal, this.locale.getDefaultLocale());

    }

}
```