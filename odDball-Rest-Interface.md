odDball REST interface
======================

The REST interface is based around a couple of key concepts: 
- Rule Sets: Read more about Rule Sets [[here|Rule Sets]].
- Cases: Individual submissions to odDball
- Accounts: Rules and cases can be segregated by account

REST interface functions
------------------------
**findCases**
`/{ruleSet}/case/`

Path Parameters:
- ruleSet: the name of the rule set (or sets, you can have a comma-separated list) for which you want to find cases.

Query Parameters:
- account: the accountId for which you want to find cases.
- transformer: controls how the result of the find is returned.
