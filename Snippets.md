## Angular localization - Snippets

* [Localizing parameters in message](#1)
* [Fallback when key not found](#2)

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

### <a name="2"/>Fallback when key not found
Custom provider:
```TypeScript
@Injectable() export class FallbackTranslationProvider implements TranslationProvider {

    constructor(private http: Http) { }

    public getTranslation(language: string, args: any): Observable<any> {
        let url: string = "";

        switch (args.type) {
            case "global":
                url += args.path + ".json";
                break;
            case "lang":
                url += args.path + language.substring(0, 2) + ".json";
                break;
            default:
                url += args.path + language + ".json";
        }

        return this.http.get(url)
            .map((res: Response) => res.json());
    }

}
```
Configuration:
```TypeScript
this.translation.addConfiguration()
    .addCustomProvider({ type: "global", path: './assets/global' })
    .addCustomProvider({ type: "lang", path: './assets/lang-' })
    .addCustomProvider({ type: "locale", path: './assets/locale-' })
    .useLocaleAsLanguage();
```
AppModule:
```TypeScript
@NgModule({
    imports: [
        ...
        HttpModule,
        LocalizationModule.forRoot({ translationProvider: FallbackTranslationProvider })
    ],
    ...
})
```
Json files: _global.json_, _lang-en.json_, _locale-en-GB.json_, _locale-en-US.json_ etc.

The service merges the providers in order: so if it doesn't find a key in _locale_ or _lang_ files, it uses the key of _global_ file.