## Why do I have an incorrect time shown on top dock?
- [Configure your PHP server with the correct timezone](https://www.php.net/manual/en/datetime.configuration.php#ini.date.timezone).
- If you can't update the php.ini file, you may [set the timezone](https://www.php.net/manual/en/function.date-default-timezone-set.php) in `index.php`.

## Is my modem/phone supported?
This is gammu issue. Please check [gammu phone database](https://wammu.eu/phones/).

If you can't find your phone, try to report it on the [gammu mailing list](https://wammu.eu/support/lists/).

## What about performance, how many SMS can kalkun handle?
This is gammu issue. It probably depends on your resources (GSM network, phone, configuration, etc).

## How do I know if my gammu-smsd is working?
On the top dock, you can see "Status".

If gammu-smsd is down, it will shown in red text.

Note: notification area is auto-refresh, you don't need to refresh it manually.

## Where can I find the gammu database schema?
It depends on how you installed gammu:

* If you compiled it yourself, it should be in gammu/docs/sql/ in the sources of gammu.
* Debian stores it in /usr/share/doc/gammu/examples/sql/
