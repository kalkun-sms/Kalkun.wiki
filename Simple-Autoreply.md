This feature implemented when some users who simply want to have automatic reply to every incoming message. No matter what is the sms contain of, that's why we called it simple autoreply.

Available configuration:
<pre>
/*
|--------------------------------------------------------------------------
| CONFIGURATION
|--------------------------------------------------------------------------
| 
| uid - identifier of which user sent the autoreply, uid 1 is the default value
| message - the message you want to sent
| 
*/
function simple_autoreply_initialize()
{
	$config['uid'] = '1';
	$config['message'] = "Thanks for sending me the message";
	return $config;
}
</pre> 


