Kalkun is written in PHP, uses the CodeIgniter Framework and follow the MVC (Model-View-Controller) pattern. It makes use of jQuery.

**Reading suggestions**
* If you are testing or developing Kalkun, set the [environment](#Set-the-CodeIgnitter-Environment) correctly
* [CodeIgniter 3 User Guide](https://codeigniter.com/userguide3/).
* [Conform to the i18n guidelines](#I18n-guidelines): Kalkun uses its own translation method which overrides the one provided by CodeIgniter. Be sure to follow them when using labels.
* [[Translate in your language|Translation]].
* [[Write a new plugin|Plugin-creation]].
* [Pull request checklist](#Pull-request-checklist)
* [Database schema](#Database-schema)
* Whenever possible follow the [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

---

# Architecture
General architecture is as follows:
```
╔════════╗   ╔═══════════╗   ╔════════════╗   ╔═════════════╗
║ Kalkun ║ ⟷ ║ DB Engine ║ ⟷ ║ Gammu-SMSD ║ ⟷ ║ Phone/Modem ║
╚════════╝   ╚═══════════╝   ╚════════════╝   ╚═════════════╝
```

# Set the CodeIgnitter Environment
To see the errors (PHP, CodeIgniter, Database...) you will have to enable it. This can be done with the CI_ENV environment variable of your web server configuration. By default we left it to `development`. In that case there errors are reported. They are *not* reported if this value is set to `testing` or `development`. Double check the value that is set for you.

For example, if your web server is Apache, set the CI_ENV variable in the `.htaccess` file.

More details in the [CodeIgniter documentation](https://codeigniter.com/userguide3/general/environments.html).

# I18n guidelines
Kalkun uses the [MessageFormatter class](https://www.php.net/manual/fr/class.messageformatter.php) for format messages that are displayed to the user. This is handy when it comes about translating parametrized strings. That's why Kalkun doesn't use the `lang()` function of CodeIgniter directly but wraps it into a call to `tr()`

When you want to output a label in the PHP source code, please enclose it in a call to the `tr(...)`. This function is defined in the `i18n_helper.php` which is usually already loaded. It applies htmlentities() to the labels. In some rare cases you may prefer to no have the label escaped by htmlentities. You can then use `tr_raw()` instead.

Note that if this PHP call is made for output in a javascript file or in the javascript part of a HTML document, quoting is handled differently. In that case, call `tr_js()` instead of `tr()`. This will escape the characters usually escaped in JSON + the HTML entities. It returns a JSON encoded string. So **it is already quoted**. As a consequence, you should not quote it again. See example below.

**Example**
- To load the i18n helper (usually you don't need to do it as it is already loaded in most cases)
```php
$this->load->helper('i18n');
```
- To get the translated label
```php
tr('Folders');
```
- If you are in javascript. (Note that <?php...?> is not enclosed in quotes. This is because tr_js returns a JSON encoded string that is already quoted).
```js
var my_variable = <?php echo tr_js('Folders') ?>;
```
- In the language file, for *Folders* there is:
```php
$lang['Folders'] = 'Mappen';
```
- As a side note, there is a third function:
```js
tr_addcslashes('"', 'Folders');
```

**Profile of the `tr()`, `tr_raw()` & `tr_js()` functions**
- 1st parameter: Label as it will be displayed in english
- 2nd parameter (optional): a context that permits to differenciate between same labels in english but with a different meaning or usage. So they might be translated differently in other languages. This is never rendered on screen. It is just used for translation identification purposes.
- as many additional parameters as needed. They are used as values for the placeholders used in the original label.
See [MessageFormatter class](https://www.php.net/manual/fr/class.messageformatter.php) for

For example:
```php
tr('{0} character(s) / {1} message(s)', NULL, 350, 5);
```
Will output:
```
350 character(s) / 5 message(s)
```

**Profile of the `tr_addcslashes()` function**
- Same as for `tr()` except we add an additional parameter before the 1st one. Its value is the character to escape.
- For example, if you quote text with `"` in js, put this character as value of that new parameter. See example above.


# Pull request checklist
- For any change to the database schema, do the change for all three DB backends: MySQL, PostreSQL & SQLite3
- Use CI3's `form_open()` & `form_close()` instead of the HTML `<form>` tag. Otherwise you will break CSRF protection.
- Properly mitigate for XSS attacks. More info in the [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html):
    - In HTML & PHP, especially in the views, be sure to escape the html entities to protect again XSS attacks. Do it this way:
    ```php
    echo htmlentities($value_to_display, ENT_QUOTES);
    ```
    - Same applies for JS. Be sure to properly escape the code to protect again XSS attacks. Use the `json_protect()` function of Kalkun this way:
    ```php
    echo json_protect($value_to_insert_in_js);
    ```
- Add the labels in the translation files (you may run the `utils/check_translation.php` script or see the result in the job that runs on the PR)
- Check that the code respects the coding style (you may run the `utils/fix_code_style.sh` script or see the result in the job that runs on the PR)


# Database schema

**Current app version** is `0.3`
**Current schema version** is `0.2.10`

Kalkun use gammu-smsd database schema with some additional tables and fields to suit the application.

![Database schema - 0.2.10](images/model-0.2.10.png)

Tables with orange mark is derived from gammu-smsd tables. To learn description for each table see [SMSD Database Structure](https://docs.gammu.org/smsd/tables.html).
Tables with blue mark is kalkun original tables.

## Additional fields
**inbox**

* id_folder
* readed

**sentitems**

* id_folder

**pbk**

* id_user

**pbk_groups**

* id_user

## Table description
- **user** - Information about user (username, password, phone number, level)
- **user_settings** - User preferences (language, paging, delivery report, etc)
- **user_inbox** - User permission for inbox
- **user_outbox** - User permission for outbox
- **user_sentitems** - User permission for sentitems
- **user_folders** - Custom user folders to archive SMS
- **sms_used** - Track SMS used by user based on date
- **member** - Save registered member, only used if SMS Member enabled
- **user_group** - Table to handle multiple group value on phonebook

> Please note that tables relationship is handled by application coding, not database.
