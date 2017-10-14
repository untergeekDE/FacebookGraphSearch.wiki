Searching on Facebook has always been notoriously bad. 

It has never been like Google, and it possibly never will be. Google takes at a look at your search terms, looks up every page containing them, and tries to order them by relevance, measured (amongst other things) in links. Facebook tries to find information somehow connected to you, which leads to the infuriating effect that sometimes, you cannot find things and people that you would like to connect to in the first place - they seem to be invisible, even if you know they exist. 

Facebook is a patronising bastard - if it thinks the information is irrelevant to you, it may hide it from you. In terms of search, you may perceive this as a bug - but it is actually a feature, once you have realized that *Facebook is not looking for keywords like Google - it is looking for relations*. 

## Objects, relations, distances ##

Facebook is a big hive of unique entities - objects. Everything on Facebook is an object, a numbered thing. You are an object. I am an object - the one stored in the database under the number [10203855861709288](https://facebook.com/10203855861709288). Mark Zuckerberg is an object: [His # is 4](https://facebook.com/4). - Well, OK, it's not the people that are objects but their profiles, but: same thing. Companies and organisations and their Facebook pages are objects. United Nations? [54779960819](facebook.com/54779960819) Cities are objects. Berlin? [111175118906315](https://facebook.com/111175118906315). 

They have taken this object thing really far at Facebook. Occupations are objects. (Lawyers? 109357025757050.) Faiths are objects. (Buddhism? 114761101868288) Even beliefs are objects. (Christian Anarchism? 257370350966760.) By the way: You may check any of these numbers just by typing them into your browser's address line after the usual innuendo: "https://www.facebook.com/", and then the number of any object. Granted: this is not perfect. Real-world entities, places, properties may exist more than once. But you get the idea. 

If Facebook was just a huge database of objects, it would be pretty much useless. The beauty of Facebook is that the database also stores connections. The original connection is those between Facebook friends, but you can also be connected to objects like employers, places, and interests. You could also evaluate how strong that connection actually is. You know that Facebook knows who your good friends are, on merit of your degree of interaction with them, or just because you labeled them as "Close Friends". Objects that are connected to close friends are, in a way, also connected to you; at least they might be interesting to you. 

And you might just as well see it the other way round, especially if you try to sell audiences to marketers: if you want to find out who might be interested in a new cutting-edge phone, you might just go looking for all the people connected to the objects "technology" and "communication". 

Incredible, isn't it? If you exploited this for search, this should turn up much better results than Google's crude keyword scans, right? There's the spirit. 

## Filtering along the graph's edges ##

In 2013 (a.k.a. teh eigth Year of Our Gracious Lord Mark), Facebook [rolled out a search](https://www.facebook.com/notes/facebook-engineering/under-the-hood-building-graph-search-beta/10151240856103920) that promised to find relevant information by selecting graph relations, and still live up to the scale of a planet-sized social network. The search engine, named "Unicorn", did just that: It found relations by comparing the relations, called "edges", of the objects, called "nodes", in the Facebook graph, calculated proximities. 

After collecting all those relational results, Unicorn filtered out the results the inquirer was not allowed to see due to privacy settings for this content. And on top of this, the Facebook engineers built a natural language parser so that users were allowed to query by typing simple command sentences like "women below 30 that live in Boston", or "friends of friends who like NASA". 

It was a desaster. 

Graph Search garnered lots of bad press emphasizing that it was, among other things, a stalking tool, and a means for sexual predators to filter out their victims. Moreover, it seems not to have caught on - it was a solution for a problem nobody had had. 

In any case, when Facebook overhauled its machine interface for querying the graph relations, the API, the user interface for accessing Graph Search was scrapped. Most of the natural language queries stopped working. 

## Sleeping beauty ##

But the Unicorn is still there, sleeping beneath the surface. It is listening to commands transmitted via the browser's address bar - specially crafted URLs call the search engine to action. And although it is far behind the original idea of what a graph search engine could do, and terribly unstable, as Facebook keeps moving and shutting down parts of the old graph engine, it is still extremely powerful. 

## Read on: ##

[An Overview of the Graph Search grammar](grammar.md)