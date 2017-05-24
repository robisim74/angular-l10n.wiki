## Angular localization - Snippets

* [Localizing parameters in message](#1)

### <a name="1"/>Localizing parameters in message
```TypeScript
@Component({
    selector: 'home-component',
    template: `
        <p>{{ 'Today' | translate:lang:{date:today | localeDate:defaultLocale:'fullDate'} }}</p>
    `
})
export class HomeComponent implements OnInit {

    @Language() lang: string;
    @DefaultLocale() defaultLocale: string;

    today: Date;

    ngOnInit(): void {
        this.today = new Date();
    }

}

```
Json:
```
{
    "Today": "Today: {{ date }}"
}
```
