Welcome to the Kalkun wiki!

Kalkun is an open source web-based SMS (Short Message Service) manager.

It uses [Gammu SMSD](https://wammu.eu/smsd/) (part of gammu family) as SMS gateway engine to deliver and retrieve messages from your phone/modem.  
Kalkun and [Gammu](https://wammu.eu/smsd/) are two separate software that work together ([quick look at the general Architecture](Developing#Architecture)).  
Once Gammu is set-up on your system you can [install Kalkun](#Setup) beside it.

**Contents of this page**
* [Setup](#Setup)
* [Features](#Features)
* [Plugins](#Plugins)
* [[ChangeLog]]
* [[Release notes]]
* [[Frequently Asked Questions|FAQ]]
* [[Contributing|]]

----

## Setup
* [[Requirements]]
* [[Setup Gammu SMSD DB]]
* [[Installation]]
* [[Configuration]]
* [[Increase setup security|Making-Kalkun-more-secure]]

## Features
* Support for MySQL, PostgreSQL and SQLite3
* [[Multi user]] & [[Multi modem]] support
* Usual folders: inbox, outbox, sentitems, spam, trash & personal folders.
* [[Conversation view|Conversation]]: SMS are grouped by phone number
* [[Spam filter]] based on [b8](https://nasauber.de/opensource/b8/)
* Phonebook, contacts, groups
* Various "compose SMS" options:
    - to a number, contact or a group
    - schedule to specific date/time or with a delay
    - reply, forward, resend
    - [[SMS merge]]
    - [[SMS template]]
* Automatic message signature
* Filter incoming messages
* [[Keyboard shortcuts]]
* [[API access|API]]
* Localization
* [[Kalkun core parameters|Configuration]]
    - Conversation grouping
    - Disable all outgoing SMS
    - [[Alternate gateways]] (send-out only) if you don't want to use Gammu backend
    - [[Append ads|SMS ads]] to your message
    - Send SMS repeatedly with [[SMS bomber]]

## Plugins
* [[Blacklist number|Plugin:-Blacklist-number]]: block messages from unwanted numbers
* [[External script|Plugin:-External-script]]: run a personal script on incoming SMS
* [[JSONRPC Api|Plugin:-JSONRPC]]
* [[Phonebook LDAP|Plugin:-Phonebook-LDAP]]
* [[Phonebook lookup|Plugin:-Phonebook-lookup]]
* [[REST Api|Plugin:-REST-Api]]
* [[Server alert|Plugin:-Server-alert]]: monitor a server/service (web server, mail server) and send an alert when it is down.
* [[Simple autoreply|Plugin:-Simple-autoreply]]: reply to incoming SMS automatically
* [[SMS credit|Plugin:-SMS-credit]]
* [[SMS member|Plugin:-SMS-member]]: create an SMS-based community
* [[SMS to e-mail|Plugin:-SMS-to-email]]: forward incoming SMS to e-mail
* [[SMS to Twitter|Plugin:-SMS-to-twitter]]
* [[SMS to WordPress|Plugin:-SMS-to-WordPress]]: publish incoming SMS to Wordpress
* [[SMS to XMPP|Plugin:-SMS-to-XMPP]]
* [[SOAP Api|Plugin:-SOAP]]
* [[STOP manager|Plugin:-Stop-manager]]: manage incoming SMS containing word 'STOP'
* [[Whitelist number|Plugin:-Whitelist-Number]]
* [[XMLRPC Api|Plugin:-XMLRPC]]
* [[How to write a Plugin|Plugin-creation]]
