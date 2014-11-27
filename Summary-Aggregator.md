A Summary Aggregator takes a stream of signals that have been received by odDball and stored as cases, and summarises them statistically, grouping by time period.  For example:

- In the case of activity by a web site user, the summary would specify a number of properties of interest (eg browser type, or day of week, or page load time).  For each of these properties, a treatment is specified, (eg The property "browser-type" might get the "collation" treatment whereby the unique values found in the selected set of cases are counted.  The property "load-time" might get a statistical treatment where averages and variances are calculated).

- In the case of lines taken from a log file, say, the number of a particular kind of error report might be counted for each hour of operation, and in this way the severity of known issues can be monitored.

Any collection of cases retrieved from odDball can be aggregated into summaries.


To aggregate cases retrieved from odDball into summaries, a summary definition must first be created to define the treatment for each property of interest.

For example, here is a summary that might be used for summarising odDball signals from web pages:

	{"summary": 
	    [
		{"name":"city", "source":"case.location.city", "treatment":"collate"}, 
		{"name":"country", "source":"case.location.country", "treatment":"collate"}, 
		{"name":"title", "source":"case.page.title", "treatment":"collate"}, 
		{"name":"origin", "source":"case.page.location.origin", "treatment":"collate"}, 
		{"name":"agent-name", "source":"derived.agent-name", "treatment":"collate"},	
		{"name":"platform", "source":"derived.platform", "treatment":"collate"},	
		{"name":"performance", "source":"derived.performance", "treatment":"collate"},	
		{"name":"hod", "source":"caseTime.hod", "treatment":"collate"},	
		{"name":"loadTime", "source":"case.loadTime", "treatment":"lognormal"}
	    ]
	}

For each property we specify:

- name: the name to be used in the summary

- source: which property of the case is to be used

- treatment: the treatment to be applied to the case

As can be seen, "collate" is the most common.  

Available treatments are:

- collate: This looks for distinct values of the property in question, and then counts occurrences in the data set of those values.

- stats1: basic statistics including minimum, maximum and average values.

- stats2: more complex statistics including minimum, maximum and average values and also variance and standard deviation.

- lognormal: as for stats 2, but assuming the property of interest follows a lognormal distribution (this is suitable for response times, for example, which can never go below zero, but which have an unlimited upper bound).

To use a summary aggregator: set the following parameters in a call to the {RuleSet}/case endpoint:

- aggregator: "summary"

- summaryDefinition: the name of the summary definition file (as above) in configuration.

- periodDivision: the subdivision of time of interest, ie for summaries of every hour, use periodDivision=1h, for weekly summaries, use 1W.

- recent: these filters will control both the range of cases selected and the period of analysis

- align (optional): if set to "clock", will ensure that the analysis periods are aligned with whole hours, days etc.

- complete (optional): if set to "true" will ensure that only complete periods are reported on. (So, for example, if periodDivision=1h, align=clock and complete=true, then no cases in the current hour will be reported on.  In contrast, if no alignment is specified, then the summary will always include all cases in the hour ending now)

- periodStart: if the period that the aggregation must cover differs from the period for which cases are selected, then periodStart and periodEnd (absolute times) can be specified.

- periodEnd: see periodStart.


Examples:

Select 8 hrs of activity from the LogBase ruleSet and summarise according to logSummary definition, for hourly periods, on the hour.  The most recent hour will be a partial hour.
`{host}/oddball-service/LogBase/case?recent=8h&aggregator=summary&summaryDefinition=logSummary&align=clock&periodDivision=1h`

Select 8 hrs of activity from the LogBase ruleSet and summarise according to logSummary definition, for hourly periods, on the hour.  The most recent hour will be a partial hour.
`{host}/oddball-service/LogBase/case?recent=8h&aggregator=summary&summaryDefinition=logSummary&align=clock&periodDivision=1h`

Select 2 days of activity from the ECBase ruleSet and summarise according to baseSummary definition, for one-day periods, breaking at midnight.  The first and last summaries will be partial summaries (unless the summary occurs at exactly midnight).

'{host}/oddball-service/ECBase/case?recent=2D&aggregator=summary&summaryDefinition=baseSummary&align=clock&periodDivision=1D&account={accountId}'
