Here are notes about what I've ported to this OSS version of the web service, what I didn't port and what things may need attention for those who decide to take this over.

# What wasn't ported

## All online web admin functions

None of the online admin functions were ported.  Why?  Tied too heavily the appengine apis and I didn't really want to reimplement them as I don't think an OSS deployment of this service really would use them.  But I will describe what was in there, what I did instead, and how someone may want to add them back, if desired.

### Application settings

Things like the default character set of all web responses, the expected format of dates in query strings, etc.  All of these settings were stored in the app datastore, read at startup into an object then accessed from there as needed.  If the settings were modified via the web, the object was recreated from the updated store entity.

**What is done now?**

The settings are just defined as static final vars in the classes that need them.  For example, the expected data format in the query string of requests for listing available monitors is just defined as a var in the EventsServlet class.

Of course, the issue with this is that a modification to this setting requires a rebuild and a redeploy of the app.  In my experience, these settings that were available just were never changed.  This made me even less excited about porting all of those admin functions.

**What to do if you want to bring it back?**

There is already a settings table in the database defined just for this kind of stuff.  I also implemented the setter and getter in the DataStore class to read & write settings to/from the db.  So all that's left would be to implement some web pages and a servlet to process those pages.  Then you'd just need to mod the existing code to grab those settings from the db and use them appropriately.

### Event monitor configuration

So this is probably the most useful thing that I didn't port.  Basically, this function allowed you to map monitors to program (event) titles via regular expressions.  Instead of a static factory to find event monitors, there was a table of mappings stored in the datastore that was looked up at runtime for each request.  This benefit of this feature was that you could switch monitors for an event type from one site to another in case one suddenly broke (i.e. you could switch to espn from mlb.com for MLB games if the mlb.com monitor suddenly broke).  Once you modified the mapping via the web config, it took effect immediately.

However, this is only useful if you have multiple monitors per sport/event.  That's no longer the case, unless someone else starts developing new monitors.  If someone does then reimplementing this feature would be quite useful.