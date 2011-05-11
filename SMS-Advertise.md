SMS Advertise is a way to append ads message to every sending messages, the ads will take place at the end of the message. 

## How to activate SMS ads? 
SMS ads is disabled by default, to activate it, open up Configuration and find SMS Advertise section. 
<pre>
$config['sms_advertise'] = FALSE;
</pre>
Change it to `TRUE`. 

## How to change ads message? 
Still on the same file:
<pre>
$config['sms_advertise_message'] = "This is ads message";
</pre>
Change it to whatever you want.     

> **Just for a note:** The longer the ads content then more SMS character will be taken, so be wise.

## How i know the SMS ads is active? 
You will see a notification "**Ads is active**" on compose window. 