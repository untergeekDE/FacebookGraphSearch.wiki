Actually, there is only one question worth answering: "Why doesn't this work?" There are a couple of possible reasons for this, a couple of things you might try.

## There might be a spelling error. ##

"page-liked" instead of pages-liked", "user-named" instead of "users-named", typing "people" instead of users, mistyping one of those infuriating commands that insist on containing an underscore, like "keywords_users" - there are so many things you can get wrong. Or the one you got it from got it wrong. 

## There might be an error in the examples. ##

If you found a bug, [please tell me](https://www.eggers-elektronik.de/99_kontakt/). 

## Searching for strings may mess up the system. ##

If you select users by name, i.e. with the /str/*STRING* identifier, and intersect it with another search, you might get strange results. One example: the following queries should be identical, once selecting a profile by name, once by ID - but they are not. (I picked the user for her unique name btw.) Strange. 

* https://facebook.com/str/stefanie%20faltus/users-named/photos-by  vs.
* https://facebook.com/100000395587015/photos-by

## It doesn't work on mobile. ##

Graph search was meant for Desktop and is not very well integrated into mobile Facebook (the one you get on your smartphone when you type facebook.com into the browser bar, and get redirected to m.facebook.com). 

When Graph Search was still a thing for Facebook - up to 2015 - it did not even work on tablets; I know because trying graph searches on my iPad, I erroneously assumed that it was not active for my account. 

## It is easy to mix object types and confuse the engine. ##

Graph Search is very sensitive to the types of data it lists - the most common (human) error is a data mismatch, for example by trying to intersect a number of events with a date and forgetting to tell Unicorn that the dates are meant to select an event, i.e. writing ["/search/str/beerfest/events-named/this-month/date/intersect"](https://www.facebook.com/search/str/beerfest/events-named/this-month/date/events/intersect) rather than ["/search/str/beerfest/events-named/this-month/date**/events/**intersect/"](https://www.facebook.com/search/str/beerfest/events-named/this-month/date/events/intersect). Or writing "events" with a /str query instead of "events-named". Or forgetting it altogether. 

If you are stuck, and Graph Search keeps returning "Sorry, we couldn't understand this search", try moving things around. It takes some trial and error to get where you want. If you are getting the white "Sorry, something went wrong" screen, it means you are on the right track - usually something like "events" instead of "events-named". 

## It does sometimes need to be switched to "English (US)". ##

Facebook rolled out Graph Search for users in the home market first, and only people with a language setting of "English (US)" could use it. As I am German and sometimes try Graph searches with a German language setting, I can testify that they do work as well - but some things do not seem to work with any other language setting than "English (US)". They are, in my experience, rare - but everything fails, that may be a reason for errors. 

## Sometimes, it just hates your guts. And your browser. ##

Getting empty results, or an error message, may go away if you use another browser, or another computer. 

## Facebook may have changed or dismantled something.##

According to sources reported by diverse media - i.e., based on hearsay - Unicorn is only still alive because the faction that wants to kill it off for good is being battled by the developers. But there is definitely no hesitation to harm it by re-engineering something else elsewhere - and then, things stop working.

In 2017, researchers noted that Unicorn queries only returned a handful of hits whatever the query was. That got restored. A bit later, selection by country stopped working, although you could still work around this by selecting the largest city in a country. - see: [Looking for places](Looking-for-places).