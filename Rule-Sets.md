A ruleSet is a set of rules (surprise!) each of which is applied to an incoming message (case).  If a match is found, then the incoming message is tagged to show which rule matched.  (Currently, 2 rule types are supported, regex rules and json/mongo rules.  Regex rules compare the incoming string to a regular expression and tags if a match is found; json/mongo rules treat the incoming string as json, and use the mongo db query syntax to determine a match).

> **regex example**: 

> This rule examines the input message content, and if it matches the regex string then it will tag the message as "diplomatic".  (This will match registration numbers of diplomatic vehicles in the UK.)

>`diplomatic:\d{3}\s?[DX]\s?\d{3}`


> **json/mongo example**: 

> This rule examines the input message, and if the contents of the userAgent property of the browser object match the string shown, then oddDall will tag the message as "YahooSlurp".

> `YahooSlurp:{"browser.userAgent" : "Mozilla/5.0 (compatible; Yahoo! Slurp; http://help.yahoo.com/help/us/ysearch/slurp)" }`

Prefixes
--------
Tags may be constructed as {prefix}.{tag}, for example `device.tablet`, which helps to organise tags.

In the rule files, this may be written as:

>`[device]`

>`tablet:{rule for tablet}`

>`laptop:{rule for laptop}`

etc., which will give the tags `device.tablet` and `device.laptop`