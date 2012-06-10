Kalkun plugin use combination of HMVC (Hierarchical model–view–controller) and hook pattern.

Every plugin can have it's own controller, model, view, library and it also can use Kalkun core resource.

## Path
All Plugin must be located on `/application/plugins/` and a plugin is represented by a folder named as plugin name and a plugin must have a core file, also named as plugin name (with php extension).

For example, if you have a plugin called `my_plugin` then it must be placed on `/application/plugins/my_plugin/` and the core file `/application/plugins/my_plugin/my_plugin.php`.

## Core file
### Header
Every plugin must have a header containing information about the plugin and it will be inserted to database.
<pre>
/**
* Plugin Name: Simple Autoreply
* Plugin URI: http://azhari.harahap.us
* Version: 0.1
* Description: Simple a.k.a stupid autoreply, reply to all incoming message
* Author: Azhari Harahap
* Author URI: http://azhari.harahap.us
*/
</pre>

### Utility function
Core file also including utility function. Utility function must be prefixed with the plugin name followed by an underscore.

* **Install**. This function called when plugin first installed into the database
<pre>
function simple_autoreply_install()
{
    return true;
}
</pre>

* **Activate**. This function called when plugin first activated
<pre>
function simple_autoreply_activate()
{
    return true;
}
</pre>

* **Deactivate**. This function called when plugin deactivated
<pre>
function simple_autoreply_deactivate()
{
    return true;
}
</pre>

## Using the hook
Format:    
`add_action(HOOK_NAME, FUNCTION_NAME, PRIORITY);`    
`add_action("message.incoming.before", "simple_autoreply", 11);`     

**Function `simple_autoreply`:**    
<pre>
function simple_autoreply($sms)
{
	$config = simple_autoreply_initialize();
    $CI =& get_instance();
    $CI->load->model('Message_model');
	$data['coding'] = 'default';
	$data['class'] = '1';
	$data['dest'] = $sms->SenderNumber;
	$data['date'] = date('Y-m-d H:i:s');
	$data['message'] = $config['message'];
	$data['delivery_report'] = 'default';
	$data['uid'] = $config['uid'];	
	$CI->Message_model->send_messages($data);
}
</pre>

## Available Hook
* message.incoming.before
* message.incoming.after
* message.outgoing
* phonebook.contact.get
* phonebook.contact.menu

## Using Kalkun core resource
<pre>
$CI =& get_instance();
$CI->load->model('Message_model');
</pre>