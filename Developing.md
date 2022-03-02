Kalkun is written in PHP, uses the CodeIgniter Framework and follow the MVC (Model-View-Controller) pattern. It makes use of jQuery.

**Reading suggestions**
* [CodeIgniter 3 User Guide](https://codeigniter.com/userguide3/).
* [Conform to the i18n guidelines](#I18n-guidelines): Kalkun uses its own translation method which overrides the one provided by CodeIgniter. Be sure to follow them when using labels.
* [[Translate in your language|Translation]].
* [[Write a new plugin|Plugin-creation]].
* [Database schema](#Database-schema)

---

# Architecture
General architecture is as follows:
```
╔════════╗   ╔═══════════╗   ╔════════════╗   ╔═════════════╗
║ Kalkun ║ ⟷ ║ DB Engine ║ ⟷ ║ Gammu-SMSD ║ ⟷ ║ Phone/Modem ║
╚════════╝   ╚═══════════╝   ╚════════════╝   ╚═════════════╝
```

# I18n guidelines
Kalkun uses the [MessageFormatter class](https://www.php.net/manual/fr/class.messageformatter.php) for format messages that are displayed to the user. This is handy when it comes about translating parametrized strings. That's why Kalkun doesn't use the `lang()` function of CodeIgniter directly but wraps it into a call to `tr()`

When you want to output a label in the PHP source code, please enclose it in a call to the `tr(...)`. This function is defined in the `i18n_helper.php` which is usually already loaded.

Note that if this PHP call is made for output in a javascript file, the final label is usually enclosed in quotes or double quotes. To prevent quoting problems when the label also uses quotes, these have to be escaped. So in this case, use `tr_addcslashes(...)`. The parameters are the same as for `tr()`, except there is a leading parameter which is the quoting system used in javascript. Example below.

**Example**
- To load the i18n helper (usually you don't need to do it as it is already loaded in most cases)
```php
$this->load->helper('i18n');
```
- To get the translated label
```php
tr('Folders');
```
- If you are in javascript
```js
var my_variable = "<?php echo tr_addcslashes('"', 'Folders') ?>";
```
- In the language file, for *Folders* there is:
```php
$lang['Folders'] = 'Mappen';
```

**Profile of the `tr()` & `tr_addcslashes()` functions**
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

**Profile of the `tr_addcslashes()` functions**
- Same as for `tr()` except we add an additional parameter before the 1st one. Its value is the character to escape.
- For example, if you quote text with `"` in js, put this character as value of that new parameter. See example above.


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
