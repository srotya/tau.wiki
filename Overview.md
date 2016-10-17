### In layman's terms

**You send your log and metric data to Tau in JSON format, write rules to find events of interest and act on them.**

Acting on an event can be sending an alert (email, webhook etc.) or running code/script (jruby, javascript etc.) or aggregating something in the event (like count unique hostnames over a window of time).

To be more precise, a Rule has condition/s which are evaluated continuously on the Events you send to Tau, if they match the engine can email you, run your code, aggregate something etc.

### Blueprint
![Overview](https://github.com/srotya/tau/blob/gh-pages/images/tau-overview.png)
This diagram shows the high-level components of Tau's engine. 

### Architecture

This is what it looks like with all the nuts and bolts.

