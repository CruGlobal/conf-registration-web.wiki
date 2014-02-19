Multi-language support can be provided by the [angular-translate](https://github.com/angular-translate/angular-translate) module.

## Language Files

Formvent translations are supported through a file which contains translated text for static text that appears throughout the app.  Static text includes but is not limited to: headers, buttons, links etc..  

### Format
Translation files should contain a simple JSON object with the following format:

locale_en_us.json
```json
{
  'GREETING': 'Hello'
}
```
locale_fr.json
```json
{
  'GREETING': 'Bonjour'
}
```
### Location
Files should be stored in /app/i18n/locale{lang_key}_{country_key}.json

### To do items
 - Document text throughout the site that need to be translated
 - Build en_us translation file
 - Implement language file loading
 - Implement language detection
 - Allow for user to choose alternate language