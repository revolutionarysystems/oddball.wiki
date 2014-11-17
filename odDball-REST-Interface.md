odDball REST interface
======================

The REST interface is based around a couple of key concepts: 
- Rule Sets: Read more about Rule Sets [[here|Rule Sets]]
- Cases: Individual submissions to odDball
- Bins: Config defined selection criteria
- Accounts: Rules and cases can be segregated by account
- Users: a user is a source of cases (typically a system user)
- Session: a session is a grouping of cases from a single user
- Episode: a series of cases from a single user or session (you can define user episodes or session episodes)

REST interface functions
------------------------
**applyRuleSet**

GET `/{ruleSet}`

Path Parameters:
- ruleSet: the name of the rule set (or sets, you can have a comma-separated list) for which you want to find cases.

Query Parameters:
- case: the data submitted to odDball.

------------------------
**findCases**

GET `/{ruleSet}/case/`

Path Parameters:
- ruleSet: the name of the rule set (or sets, you can have a comma-separated list) for which you want to find cases.

Query Parameters:
- see [[odDball Query Retrieval]]  
This details case selection, and a variety of post-retrieval processing options - transformation, aggregation and tagging-on-retrieval.

(This details case selection, and a variety of post-retrieval processing options - transformation, aggregation and tagging-on-retrieval.)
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
**clearRuleSet**

POST `/{ruleSet}/clear`

Completely clear the ruleSet, including any cases processed using it.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters: None

------------------------
**reloadRuleSet**

POST `/{ruleSet}/reload`

Reload the rules from config file, preserving any inserted rules.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters: None

------------------------
**findDistinctSessionId**

POST `/{ruleSet}/sessionId`

Retrieve all distinct sessionId's for the ruleSet, within the constraints of the other parameters.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find sessionIds.
- recent: A numerical value, giving a period in minutes to find sessionIds.
- transformer: the name of a jsont (JSON Transformer) to apply to the result.

------------------------
**findCasesForSession**

POST `/{ruleSet}/sessionId/{sessionId}`

Retrieve all cases for a specific sessionId for the ruleSet, within the constraints of the other parameters.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find cases.
- *recent: tbd*
- transformer: the name of a jsont (JSON Transformer) to apply to the result.

------------------------
**findLatestCaseForSession**

POST `/{ruleSet}/sessionId/{sessionId}/latest`

Retrieve the most recent case for a specific sessionId for the ruleSet, within the constraints of the other parameters.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find the latest case.
- transformer: the name of a jsont (JSON Transformer) to apply to the result.


------------------------
**findDistinctUserId**

POST `/{ruleSet}/userId`

Retrieve all distinct userId's for the ruleSet, within the constraints of the other parameters.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find userIds.
- recent: A numerical value, giving a period in minutes to find userIds.
- transformer: the name of a jsont (JSON Transformer) to apply to the result.

------------------------
**findCasesForUser**

POST `/{ruleSet}/userId/{userId}`

Retrieve all cases for a specific userId for the ruleSet, within the constraints of the other parameters.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the userId for which you want to find cases.
- *recent: tbd*
- transformer: the name of a jsont (JSON Transformer) to apply to the result.

------------------------
**findLatestCaseForUser**

POST `/{ruleSet}/userId/{userId}/latest`

Retrieve the most recent case for a specific userId for the ruleSet, within the constraints of the other parameters.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find the latest case.
- transformer: the name of a jsont (JSON Transformer) to apply to the result.

------------------------
**findCasesForQuery**

POST `/{ruleSet}/query`

Retrieve cases for a specific userId for the ruleSet, according to the constraints expressed in the query.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- query: a query, expressed in mongo db - compatible json, to select from the cases.
- account: the accountId for which you want to find the cases.
- transformer: the name of a jsont (JSON Transformer) to apply to the result.

------------------------
**findDistinctBins**

POST `/{ruleSet}/bin`

Retrieve the set of bins applicable to this ruleSet/accountId.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find the bins.


------------------------
**findCasesForBin**

POST `/{ruleSet}/bin/{binLabel}`

Retrieve the cases in the specified bin.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find the cases.
- binLabel: the bin in which you want to find cases.
- transformer: the name of a jsont (JSON Transformer) to apply to the result.


------------------------
**findDistinctPropertiesForBin**

POST `/{ruleSet}/bin/{binLabel}`

Retrieve distinct value of a specified property, from values in a bin.

Path Parameters:
- ruleSet: the name of the rule set.

Query Parameters:
- account: the accountId for which you want to find the cases.
- binLabel: the bin in which you want to find the distinct values.
- property: the json path to the property in the cases stored.
- recent: A numerical value, giving a period in minutes to find userIds.



