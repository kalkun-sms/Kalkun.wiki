Kalkun configuration file is located in `application/config/kalkun_settings.php`.

By default, you don't have to config/change anything on this file, you only config it when you want to enable/disable certain features like:
- Enable/disable conversation grouping
- Enable/disable all outgoing SMS
- Use an [[alternate gateway| Alternate gateways]] (send-out only) if you don't want to use Gammu backend
- Enable/disable [[appending ads|SMS ads]] to your messages
- Enable/disabled [[SMS bomber]]
- Set the user that will receive the incoming messages if no user matches the SMS content. See [[Multi user]].
- Configure [[Multi modem]]

If you want to send WAP links:
- Set the path to gammu and to the gammu configuration file
