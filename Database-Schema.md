**Current app version** is `0.3`     
**Current schema version** is `0.2.10`

Kalkun use gammu-smsd database schema with some additional tables and fields to suit the application. 

![Database schema - 0.2.10](http://kalkun.sourceforge.net/media/images/schema/model-0.2.10.png)

Tables with orange mark is derived from gammu-smsd tables. To learn description for each tables see [SMSD Database Structure](http://wammu.eu/docs/manual/smsd/tables.html).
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
**user** - Information about user (username, password, phone number, level)     
**user_settings** - User preferences (language, paging, delivery report, etc)     
**user_inbox** - User permission for inbox     
**user_outbox** - User permission for outbox     
**user_sentitems** - User permission for sentitems     
**user_folders** - Custom user folders to archive SMS     
**sms_used** - Track SMS used by user based on date     
**member** - Save registered member, only used if SMS Member enabled     
**user_group** - Table to handle multiple group value on phonebook     


<pre>
Please note that tables relationship is handled by application coding, not database.
</pre> 