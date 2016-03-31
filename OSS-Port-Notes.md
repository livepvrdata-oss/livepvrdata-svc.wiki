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

So this is probably the most useful thing that I didn't port.  Basically, this function allowed you to map monitors to program (event) titles via regular expressions.  Instead of a static factory to find event monitors, there was a table of mappings stored in the datastore that was looked up at runtime for each request.  The benefit of this feature was that you could switch monitors for an event type from one site to another in case one suddenly broke (i.e. you could switch to espn from mlb.com for MLB games if the mlb.com monitor suddenly broke).  Once you modified the mapping via the web config, it took effect immediately.

However, this is only useful if you have multiple monitors per sport/event.  That's no longer the case, unless someone else starts developing new monitors.  If someone does then reimplementing this feature would be quite useful.

**What is done now?**

Instead I've created a factory class called `MonitorFactory`.  This class basically does the same thing the old feature did, except it's implemented in the code meaning that to change the mappings requires a recompile and redeploy.  Not as dynamic a solution, but unless someone starts implementing new, additional monitors for existing events then you won't be modifying monitor mappings too often anyway.

**What to do if you want to bring it back?**

As with all of this web admin functions, create a table in the database, create web pages to accept user input then write a servlet to process those web pages and read/store the data into the db.  Finally, modify the existing code to refer to the dynamic data in the db at runtime instead of using the factory class to find monitors.

## Billing Config/User Editor

The original code base I inherited long ago had the beginnings of a model to do micro billing for data lookups, etc.  This was never enabled.  I did not port any of this code.

The user editor allows modifications to users.  Though never enabled/enforced, there was code on the server side to require authentication via Google Account APIs -- which would have tied in with the plans for micro billing above.  Requests to the web service would then have to be signed in order to be processed.  There was a documented api for request signing, which I even implemented in the various client libraries I produced for this service over the years.  This feature was never enabled either and was abandoned when I inherited the code.  I did not port any of this code; most of it was proprietary and not mine to share anyways.

**What is done now?**

Nothing.  None of this code was ported.  All of this code was proprietary and vendor locked.  An OSS version wouldn't need any of this code anyway.

**What to do if you want to bring it back?**

Put your thinking cap on.  I can't share any of this code.

## User Options

When you visited the web site and logged in with your Google creds, you could then visit this user options page, which provided you things like an api key, etc.  This was all to do with request signing, as mentioned above.  The OSS port of this service does not deal with user auth, request signing, etc.  None of this was ported.

**What is done now?**

Nothing.  None of this code was ported.

**What to do if you want to bring it back?**

You're starting from square one.  I've got nothing to share here.  I will say that if someone went down this road, you're basically getting into data mining of user's habits.  A slippery slope, imho.

## Override editor

So this is something that will have to be dealt with by those who take this over.  The override editor is this mapping of team names as seen in the EPG data vs. the team name as seen in the monitor data.  For example, Gracenote (aka Tribune, Zap2It, etc.) will use "Toronto Blue Jays" in their data, but mlb.com will just use "Blue Jays" so you have to be able to map those values in order to find the game data.

The feature was ported internally in that there is a couple of tables in the db to store these mappings along with the function in the DataStore class to read mappings as needed.  I even preload the database with common mappings for MLB, NHL, NFL and NBA.  So anytime you deploy a new container of this app those 4 sports should be good to go.  There are map files in the source tree that can be modified as needed.

What isn't ported is any kind of mechanism to add new entries to a running application.  For the big 4 sports, it shouldn't be necessary.  Where it is necessary is for NCAA.  The appengine datastore has a tonne of mappings accumulated over the years for NCAA school mappings.  Unfortunately, the only way to pull those mappings out from the datastore is to write additional code to do it.  Couldn't bring myself to bother, sorry.  So there are no mappings for the NCAA in the database and no way to put them into the database at runtime.  This needs to be fixed.

**What is done now?**

Unfortunately, nothing.  The big 4 are preloaded with static map files, but there's nothing for NCAA.

**What to do if you want to bring it back?**

So the only thing you need to do is create some web pages to accept mapping info and a servlet to process the form and write the data to the db.  You'll need to add a setter to the DataStore class to add new mappings to the db, but that's easy.  What I recommend is that these pages be protected by a password or something to prevent anyone from being able to modify the mappings.  Basically admins only can mod the map.  I had a mechanism implemented to allow users to submit requests for map mods, but, honestly, the majority of requests were invalid and I ended up just turning it off and dealing with mods to the map myself.

The data structures that clients might send for map mod requests is ported (more on that below), but it would be a lot of work to reimplement the feature.  As I say, I'd recommend just creating a protected form for admins only.

If you do nothing here then the NCAA monitors aren't very useful as users will have to create local overrides to monitor a large majority of the games (i.e. Gracenote uses "North Carolina" and espn uses "UNC" -- now you see the problem).

## Today's most recorded

On the old web site, you may have noticed on the left column there was a table showing "today's most recorded" shows.  This was an aggregate calculation, not tracking any single user's habits.  Basically, users would ask the service for info about everything they recorded, even things that couldn't be monitored.  The service just stored a count of what the collective group of users were asking about and determined what the most popular shows were for any given day.

**What is done now?**

Nothing.  None of this was ported.

**What to do if you want to bring it back?**

Record the details of requests as they come in, etc., etc.  Again, I warn that heading down this road is equivalent to tacking user habits.  An aggregate picture may not be as slippery a slope, but still something to be careful about.  Don't think this is appropriate for an OSS version so I didn't port any of this code.

# What was ported

## Status queries

This is obviously the heart and soul of this app.  Clients send requests to `/query` along with an encoded json object (more details on those data structs below) and in response they get a json struct of status info for that event, which they then act on as desired (extend recordings, etc.).

So the port has this servlet class called `StatusServlet`.  Very tiny, but gets the job done.  This servlet handles the request, finds a monitor, does the lookup, and returns a json struct in response.

## Monitored events

The old web site had this web page available at `events.groovy`, `events.jsp` and `events.html` that listed all of the events available to be monitored for the given date (today, if no `date` param was passed in the request).  This is important for users, especially for college events where an override is likely necessary until someone fixes the mapping issues outlined above.  This page shows the events as the monitor source sees them, allowing users to create necessary overrides, etc.

I did port this page, but the page I created is just a plain text dump of the info instead of an html page with tables, etc.  It's all in the `EventsServlet`.  A little tlc to pretty it up might be necessary, but that's up to those who take this over.

## Common data structures

So I wrote a C# and Java client library for this web service a few years back.  The Java library is what is used by the SRE plugin.  The C# library is (or was) used by another pvr project to do similar things that SRE is doing.

I managed to find that project on googlecode and exported it to github.  It is available [here](https://github.com/livepvrdata-oss/livepvrdata-clients).

This is significant because the json data structures that this client will send and expect to receive in response are exactly the various classes found in the `com.github.livepvrdata.common.data` package (and "sub" packages of it).

Because of this, if you change these classes **you will break all existing clients!**  I'm not saying you can't modify these data structures, I'm just saying that if you do, you will likely need to create a new client library and make it available to the various clients accessing the service.  In the case of SageTV/SRE, that person is also you.

You *could* add fields to the data structures and you shouldn't break the existing clients.  Under the hood, both the server and the client uses Google GSON to map json <-> pojo and it can handle additional fields.  But either way, if you don't want to break any existing clients out in the wild then you must treat all the classes in this package with special care.

Some of the classes are no longer supported by the server.  Things like `OverrideSubmissionRequest` (and the corresponding response object).  As I mentioned above, I did not port the online handling of map updates.  But the clients in the wild still know how to produce these requests and send them and so I've included all these data structures in case someone wants to bring them back to life.  (As an aside, if a client were to send an override request to this port of the server, it would result in a 404 error response.)

## Datastore

A datastore in the form of an SQL database was ported.  The original app used Google Appengine's Datastore (NoSQL db).  I've decided to go with an embedded Apache Derby database.  This decision is not without its problems, but I will discuss that in more detail when we talk about the deployment of the docker container to the cloud.

## Caching

Was memcache via appengine; now ehcache.  Memory only cache, etc.

details to come...

## Monitors

Basically dumped verbatim except slight mods to utilize the new cache and datastore apis.  All groovy code, etc.

details to come...

## J2EE Runtime

Was Appengine's runtime for Java; now a docker container with Jetty 9.x

(details to come)

## Deployment of container to the cloud

Used IBM Bluemix; ran into issues

  * volumes can only be mounted and written by root
  * volumes are provided as nfs mounts on bluemix; appears derby doesn't like that
  * discuss why  a volume is pretty important to use for the db in production
  * discuss sol'n/workaround ideas (i.e. leverage cloud privder's db services instead of embedded derby, etc.)

*Anything else??*