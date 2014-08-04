odDball REST interface
======================

The REST interface is based around a couple of key concepts: 
- Rule Sets: Read more about Rule Sets [[here|Rule Sets]]
- Cases: Individual submissions to odDball
- Accounts: Rules and cases can be segregated by account
- Users: a user is a source of cases (typically a system user)
- Session: a session is a grouping of cases from a single user
- Episode: a series of cases from a single user or session (you can define user episodes or session episodes)

REST interface functions
------------------------
**findCases**

`/{ruleSet}/case/`

Path Parameters:
- ruleSet: the name of the rule set (or sets, you can have a comma-separated list) for which you want to find cases.

Query Parameters:
- account: the accountId for which you want to find cases.
- transformer: controls how the result of the find is returned.

------------------------
**findCases**

GET `/{ruleSet}/case/`

Path Parameters:
- ruleSet: the name of the rule set (or sets, you can have a comma-separated list) for which you want to find cases.

Query Parameters:
- account: the accountId for which you want to find cases.
- transformer: controls how the result of the find is returned.

------------------------
**showRules**

GET `/{ruleSet}/rule/`

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- transformer: controls how the result of the find is returned.
- prefix: the tag prefix for which you want to find rules.
- source: the source of rules (`config`, for rules hand-configured or `inserted`, for learned rules).

------------------------
**saveRules**

GET `/{ruleSet}/rule/save`

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- transformer: controls how the result of the find is returned.
- prefix: the tag prefix for which you want to find rules.
- source: the source of rules (`config`, for rules hand-configured or `inserted`, for learned rules).

Rules will be saved in a file constructed as {ruleSet}.{prefix}.{source}.  If either prefix or source is null, "ALL" will be used in the file name.

------------------------
**insertRule**

POST `/{ruleSet}/rule`

Add a rule.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- label: The tag for the rule.
- prefix: the tag prefix for the rule.
- rule: The string to be matched (how it is matched depends on the rule set type)

Rules added in this way will be given a source of "inserted", and will be transient, unless explicitly saved.

------------------------
**findDistinctSessionId**

POST `/{ruleSet}/rule`

Retrieve all distinct sessionId's for the ruleSet, within the constraints of the other parameters.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find sessionIds.
- recent: A numerical value, giving a period in minutes to find sessionIds.
- transformer: the name of a jsont (JSON Transformer) to apply to the result.

------------------------
**findDistinctSessionId**

POST `/{ruleSet}/sessionId/{sessionId}`

Retrieve all cases for a specific sessionId's for the ruleSet, within the constraints of the other parameters.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find cases.
- *recent: tba*
- transformer: the name of a jsont (JSON Transformer) to apply to the result.


