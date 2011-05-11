Start from 0.2 version, Kalkun now support multiuser, it means Kalkun can handle many user on simultaneously login to the system, every user has it's own session and will not get interrupted each other.     

Every user has its own Folder (Inbox, Outbox, Sentitems), Custom Folders, Phonebook, and Settings. 

## How user get message to his/her inbox?
Yes, because you have only one identifier, a.k.a your phone/modem number, there must be someway to route the message to specific user inbox, not all user. The answer is by including @username on your message body, eg. your username is john, then you must tell all people that want to send you sms by including @john on the message body.

Example sms:
<pre>
Hi @john, how are you?
</pre>

then, this sms will route to john inbox. 

## What if no @username match on the system? 
If no @username match on the system, the message will be routed to **Inbox Master**, default value is '1', means you're first user ID on the system created by Kalkun, you can change it on [[Configuration]]. 

> **Note:** you can't delete Inbox Master user, if you want to delete it, you must assign Inbox Master to somebody else, then delete it. 