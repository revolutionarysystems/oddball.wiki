###Introduction

odDball is an analysis engine for receiving a flow of incoming signals (from say a website, or the log lines from another system, or a stream of financial records), analysing and profiling these with a view to building up a picture of normal flow, and hence providing a way of identifying abnormal activity (odDballs).

Data flows can be analysed and retrieved using a range of tools and techniques.

Derived data flows can be constructed, such as episodes and time-based summaries, and these can themselves be analysed using the full range of odDball tools.

###Flow

####Incoming
- Incoming data is optionally passed through a [[JSONT]] transformation stage.  This can be useful for ensuring conformity between disparate data sources, as well as for performing initial computations.
- Incoming data is then submitted to one or more ruleSets, for profiling.  This checks the incoming signal against a battery of tests, to look for known profiles.  The result is the addition of a number of standard elements to the signal (tagging timestamp, tags, values derived from tags, values derived from the case's own timestamp, the ruleSet name, and an id)
- Based on a ruleSet setting, the case is saved either to a persistent dataStore, or just in memory.

####Retrieval
The following optional stages apply for retrieval
- Filtering: logical conditions to choose the cases to be retrieved.  Any properties of the case may be used, and commonly used conditions are provided via specific parameters.  See [[odDball Query Retrieval]].
- Selector: used to pick most recent or earliest few cases
- Distinct values: used to pick unique values from large sets of data
- Transformation: used to reshape the case into purpose-specific formats
- Aggregation: used to assemble many cases into a derived series of aggregated cases, most notably:
-- Episodes: signals from a single agent or from a single series may form typical patterns, or episodes
-- Summaries: signals from a given time period may be summarised into a single statistical record for comparison purposes.  Extensive options are available for summarising cases.
- Comparison: used to compare individual cases or episodes (or, envisaged, summaries) against reference datasets (typically summaries based on relevant historical extracts).
- Tagging: on retrieval, the resulting record may be again put through an odDball tagging engine ruleSet.  In this way derived data streams (like episodes or summaries) may themselves be analysed for odDness.  Optionally, these cases may be persisted as an independent data series.

The last three stages mentioned (transformation, aggregation, comparison and tagging) may be arranged in any order, and if desired, multiple times, into a "processor chain".  A processor chain can be predefined as part of user configuration.  (For example one may wish to aggregate into episodes, tag the episodes, aggregate the episodes into summaries, and then tag the summaries - all in one request).

The entire retrieval process can be processed (in the same request) for each distinct value of any persisted property (for example, for each distinct city in the requested).  The parameter "forEach" governs this, eg "forEach=case.location.city".
