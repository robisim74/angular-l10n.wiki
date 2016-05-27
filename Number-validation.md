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
<md-card>
    <md-card-title>{{ 'NUMBERS' | translate:lang }}</md-card-title>
    <md-card-content>
        <form [ngFormModel]="numberForm" (ngSubmit)="onSubmit(numberForm.value)">
            <div>
                <md-input placeholder="{{ 0 | localedecimal:defaultLocale:digits }}" ref-decimal="ngForm" [ngFormControl]="numberForm.controls['decimal']"
                    [(ngModel)]="value" (keyup)="decimal.control.valid ? parsedValue : parsedValue = null" style="width: 100%"></md-input>

                <div *ngIf="decimal.control.hasError('format') && value != ''" style="color: #D32F2F;">
                    {{ 'NUMBER_IS_INVALID' | translate:lang }} {{ 0 | localedecimal:defaultLocale:digits }}
                </div>
                <div *ngIf="decimal.control.hasError('minValue') && value != ''" style="color: #D32F2F;">
                    {{ 'MIN_VALUE_ERROR' | translate:lang }} {{ minValue | localedecimal:defaultLocale:digits }}
                </div>
                <div *ngIf="decimal.control.hasError('maxValue') && value != ''" style="color: #D32F2F;">
                    {{ 'MAX_VALUE_ERROR' | translate:lang }} {{ maxValue | localedecimal:defaultLocale:digits }}
                </div>
            </div>
            <br>
            <button type="submit" [disabled]="!decimal.control.valid" md-raised-button color="primary">{{ 'SUBMIT' | translate:lang }}</button>
            <br>
            <br>
            <p>{{ 'NUMBER_VALUE' | translate:lang }} {{ parsedValue }}</p>
        </form>
    </md-card-content>
</md-card>
```
and the code of the component is the following:
```TypeScript
import {Component} from '@angular/core';
// FormBuilder with NgFormControl.
import {FormBuilder, ControlGroup} from '@angular/common';
// Angular 2 Material.
import {MD_CARD_DIRECTIVES} from '@angular2-material/card';
import {MD_INPUT_DIRECTIVES} from '@angular2-material/input';
import {MdButton} from '@angular2-material/button';
// Services.
import {Locale, LocaleService, LocalizationService, LocaleParser} from 'angular2localization/angular2localization';
// Pipes.
import {TranslatePipe} from 'angular2localization/angular2localization';
import {LocaleDecimalPipe} from 'angular2localization/angular2localization';
// Directives for FormBuilder with NgFormControl.
import {LocaleNumberValidator, validateLocaleNumber} from 'angular2localization/angular2localization';

@Component({
    templateUrl: './app/validation.component.html',
    pipes: [TranslatePipe, LocaleDecimalPipe],
    directives: [LocaleNumberValidator, MD_CARD_DIRECTIVES, MD_INPUT_DIRECTIVES, MdButton]
})

export class ValidationComponent extends Locale {

    value: string = "";

    // Options.
    digits: string = "1.2-2";
    minValue: number = -Math.round(Math.random() * 10000) / 100;
    maxValue: number = Math.round(Math.random() * 10000) / 100;

    parsedValue: number = null;

    // FormBuilder with NgFormControl.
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