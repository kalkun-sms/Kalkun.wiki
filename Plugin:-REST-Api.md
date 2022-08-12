> Note: This is a plugin, you need to install it before use.

The REST API takes these parameters.
- `phoneNumber` (mandatory) : the recipient phone number **in international format**
- `message` (mandatory) : your text message
- `SenderID` (optional)

The fields have to be correctly URL-encoded. For example, the plus sign `+` must be replaced by `%2B` (otherwise `+` is  interpreted as a space character). Space character would have to be `%20`.

URL for `+123456`, would be:
```
http://kalkun-url/index.php/plugin/rest_api/send_sms?phoneNumber=%2B123456&message=testing
```
If you want to set a SenderID, add this additional parameter to the URL : `&SenderID=`


You can test this either by entering this URL in your browser, or by using `curl` this way:
```
curl http://kalkun-url/index.php/plugin/rest_api/send_sms?phoneNumber=%2B123456&message=testing
```

## How to enable/disable it?
This is a plugin:
- To enable, install the plugin in Kalkun
- To disable, uninstall the plugin in Kalkun
