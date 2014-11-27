What is odDball?
================
odDball is a tool (at this time in an early development stage) for performing pattern analysis on streams or sets of data items.  It is in the first place most concerned with identifying anomalies ("odDballs") within data sets.  Of course, to identify what is abnormal, you need to have some sense of what is normal.  So odDball is also very useful for in classifying and characterising "normal" data into categories of interest (or in odDball terms "tagging cases and then looking in the bins").  In this way odDball becomes is a tool for understanding your dataset.

odDball will pick up anomalies in the raw data submitted, but can also pick up anomalies in patterns of data.

* patterns in time: a sequence of cases is received, each case is unremarkable, but the pattern is anomalous.  odDball can handle this by aggregating the events in the sequence into an "episode", and then subjecting the episode to analysis.

* statistical summaries:  the distribution of cases in bins (over time, or over any partition of the overall dataset) can itself be treated as input data, and anomalies can be identified.  ("Sales in London yesterday were anomalous")

odDballs rules are malleable, and are intended to be refined in a feedback loop, either automatically, or with the aid of human judgement.

odDball supports various ways of reporting its results, and has a rich API to achieve this.

--------------------
... more to come ...

Archiving and condensing data through time and other dimensions.

Automatic learning

