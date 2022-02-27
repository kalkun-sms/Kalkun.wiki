Translating Kalkun to your own language is really easy.

1. Download the translation file:
    - If your language is already available in Kalkun, [get the `kalkun_lang.php` source file for your language by entering the directory for you language](https://github.com/kalkun-sms/Kalkun/tree/devel/application/language).
    - If your language is not yet in Kalkun, get the [latest source code for English translation](
https://raw.githubusercontent.com/kalkun-sms/Kalkun/devel/application/language/english/kalkun_lang.php).

1. Open the file with a text editor and start translating each line. Translate only the part that is after the `=` sign. This is PHP syntax.

1. Be sure to leave the [placeholders](#Placeholders) unchanged. You can put them wherever you want in the translation label, but leave them as it.

## Example
You should see PHP variables like this one:
```
$lang['Kalkun: Web based SMS Management'] = 'Kalkun: Web based SMS Management';
$lang['Dashboard'] = 'Dashboard';
$lang['Folders'] = 'Folders';
$lang['My Folders'] = 'My Folders';
```

Change the string based on your language, e.g. Bahasa should be like this:
```
$lang['Kalkun: Web based SMS Management'] = 'Kalkun: Manajemen SMS Berbasis Web';
$lang['Dashboard'] = 'Dasbor';
$lang['Folders'] = 'Berkas';
$lang['My Folders'] = 'Berkas Pribadi';
```

##  Placeholders

You may encounter placeholders like `{0}`, `{1}`, `%count%`... in the values. Please translate the text and keep these placeholders as is.

Placeholders like `{0}` or `{1}`... are replaced by PHP compile time. They follow the syntax of PHP [MessageFormatter class](https://www.php.net/manual/fr/class.messageformatter.php).

Placeholders like `%count%` are for labels that are used in JavaScript. They will be replaced in JavaScript code.

## Submit your translation file
Open (preferably) a [Pull Request](https://github.com/kalkun-sms/Kalkun/pulls) or file an [Issue](https://github.com/kalkun-sms/Kalkun/issues) with your file attached.

For a new language:
- be sure to create it an directory following codeigniter language (AKA idiom) naming scheme. See [CI3 Language Class](https://codeigniter.com/userguide3/libraries/language.html) and [list of idioms](https://github.com/bcit-ci/codeigniter3-translations/tree/develop/language).
- please also add a copy for your language of the other used translation file. Typically `date_lang.php` & `pagination_lang.php`... See full list of these files in a any other language directory of kalkun. These translated files should be grabbed from [codeigniter3-translations repo](https://github.com/bcit-ci/codeigniter3-translations/tree/develop/language).