##odDball Query Retrieval

###URL

All of the following options apply to the odDball "case" url (as parameters)

GET `/{ruleSet}/case/`

###Filters:
The following odDball parameters act as filtering clauses. 
- **account** - restricts cases to those associated with a particular account.  The "_all" value (if permitted by security options) will show cases unrestricted by owner.
- **recent** - cases timestamped more recently than the **period** given (eg recent=2D means in the most recent 2 days)
- **ago** - cases timestamped earlier than than the **period** given (eg ago=14D means older than 4 days ago)
- **since** - cases more recent than the explicit **time** given (eg since = 1416225600000 means after that time)
- **before** - cases less recent than the explicit **time** given (eg before = 1416225600000 means before that time)
- **series** / sessionId - cases from a specific series (or equivalently, sessionId)
- **agent** /**userId** - cases from a specific agent (or equivalently, userId)
- **query** - an explicitly specified query (in mongo-like syntax) (eg query={"case.location.city":"farnham"})
- **binLabel** - the label of a pre-configured query (a "bin")

These can be combined at will.

Note: periods are expressed in terms of the following units:
- Y - "year" actually 365 days
- M - "month" actually 30 days
- W - week
- D - day
- h - hour
- m - minute
- s - second

Absolute Times are expressed in terms of milliseconds since January 1, 1970 00:00:00.000 GMT.

###Selector

Once the filters have been applied, a **selector** parameter may be used, typically to get the most recent case. This simply extracts the latest (or earliest) timestamped cases.

- **selector** - "latest", "earliest", "latest n", "earliest n" (eg selector=latest 5)

###Distinct

Once the filters have been applied a **distinct** parameter may be used, to get all unique values of a property, passed as the value of the "distinct" parameter.

For example, to find all values of "location.city" in the last 2 days, use something like: recent=2D&distinct=case.location.city

Note: if "distinct" is used, this will be the basis of the response.  None of the further retrieval processing options described below apply (because, presumably, the list of distinct values was precisely what was wanted).

##Transformer

Any retrieval from oddball can have an outgoing JSONT transformation applied ([[JSONT Syntax]]?)
- **transformer** - name of config file to be applied

##Aggregator

A set of cases retrieved from oddball can be aggregated.  Transformed cases can themselves be aggregated. At the time of writing, these options are available.
- **aggregator=episode** - treat the cases as events in an episode.  Details available here: [[Episode Aggregator]]
- **aggregator=summary** - summarise the cases in given time bands using statistical methods.  Details available here: [[Summary Aggregator]]

##Tagger

Any cases retrieved from oddball can be tagged (passed through an oddball ruleSet) on retrieval. Additionally, transformed and aggregated results can themselves be tagged (ie, you can retrieve some cases, transform them, aggregate the transformed cases, and then tag the aggregated cases).  Optionally, these can themselves be persisted into a data stream in oddball.

- **tagger** - ruleSet name [[Tagger]]

##Comparator

##ProcessorChain

##Processor


