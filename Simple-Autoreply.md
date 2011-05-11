This feature implemented when some users who simply want to have automatic reply to every incoming message. No matter what is the sms contain of, that's why we called it simple autoreply.

Off course this feature disabled by default, you need to change the config in [[Configuration]].

<pre>
/*
|--------------------------------------------------------------------------
| Simple Autoreply (Experimental)
|--------------------------------------------------------------------------
|
| Always reply (automatically) every incoming message
|
*/
$config['simple_autoreply'] = FALSE;
$config['simple_autoreply_uid'] = '1'; // set user id who sent the message, must be valid ID
$config['simple_autoreply_msg'] = "Thanks for sending me the message";
</pre>

Change `$config['simple_autoreply']` to `TRUE` to enable this feature.     
`$config['simple_autoreply_uid']` is an identifier which user sent the autoreply, uid 1 is the default value.      
`$config['simple_autoreply_msg']` is the message you want to sent.     


