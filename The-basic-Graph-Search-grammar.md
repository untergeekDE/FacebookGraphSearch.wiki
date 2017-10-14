Facebook is a social network, which means that data is stored in a network structure. Mathematically put, the data stored in Facebook makes up a graph, a structure made up of

* "nodes" - objects with a unique ID number
* "edges" - relations between the objects, which may work as a data selector choosing all other data connected to an object by this special type of relation

Most of the time, Graph Search queries are of the type: 

https://facebook.com/search/*OBJECT-ID*/*SELECTOR*/

where the relation selects all the other objects that are connected to the ID'd object via the relation named. Example: https://facebook.com/4/pages-liked returns all pages - objects - that are connected to Mark Zuckerberg's profile by virtue of him liking them. 

## Specifiers ##

There are searches where it is possible to add a specifier, for example a date range for employment queries: http://facebook.com/search/77691342723/employees/past selects former Vodafone employees while http://facebook.com/search/77691342723/employees/present shows people still employed with the company, according to their profile. 

## Set logic - Querying more than one relation ##

Queries may be chained by adding a command telling the machine what to do with the sets from each query: 

* /search/str/*OBJECT-ID*/*RELATION*/*OBJECT-ID*/*RELATION*/**intersect** returns hits selected by the first AND the second query
* /search/str/*OBJECT-ID*/*RELATION*/*OBJECT-ID*/*RELATION*/**union** returns the hits from both queries, i.e. hits selected by the first OR second query

More than one query may be chained, and the logic operators may be combined: 

* /search/*USER1-ID*/friends/union/*USER2-ID*/friends/union/str/hamburg/pages-named/residents/intersect 

returns people living in Hamburg who are friends with either USER1, or USER2, or both. 

### Don't try to mix different types of data ###

intersect and union are sensitive to mixing different types of results - if you try to intersect a query returning employers with one selecting a city without further 

### Processing query results without intersect or union ###

Some types of selectors process a single object as well as a list of them - you may, for example, use the /stories-by selector with a single person's user ID, or with a whole list selected by /*PAGE-ID*/employees/: 

http://facebook.com/search/77691342723/employees/stories-by/, or even https://facebook.com/search/str/Vodafone/pages-named/employees/stories-by/ works fine, even without a closing /intersect. If you add an /intersect to this query, it won't do any harm though. 

### Yes, SQL knows intersect, union and exclude. Unicorn doesn't. ###

Anything with /exclude does not work. Although a [2013 Unicorn paper](https://research.fb.com/publications/unicorn-a-system-for-searching-the-social-graph/) mentions methods for excluding selected data from the hit set, no commands to do so have been found so far. 

## Types of object ## 

* users - i.e. the ID for the profile of real persons
* pages - i.e. entities from the real world that are not real persons (companies, brands, but also interests, occupations, locations)
* groups
* events

There are also content data types like photos or videos. 

Fun fact: As a page admin, you can change your page's type from a fan page to a location by adding an address. 

## Identifying objects ##

Objects are identified either by their ID - a unique 64-bit number - or via the [string selection method described below](The-basic-Graph-Search-grammar#selecting-by-name). 

### Acquiring object IDs ###

The ID for a profile, or a page, can be find in the source code of the page: Looking for "profile-id:" in a profile's HTML source, and for "page-id:" in a page's, will find the ID number. Luckily, there are tools that for that: Henk van Ess' https://graph.tips Graph Search tool works fine, http://lookup-id.com is another tool, financed by ads, that finds the 

### Testing object IDs ###

IDs may be tested just by adding to a "https://facebook.com" address: https://facebook.com/4 takes you to Mark Zuckerberg's profile page. 

### Selecting by name ###

An object identifier may be replaced by a string-based query: 

/str/*SEARCH-STRING*/*DATA-TYPE-SELECTOR*/

#### Search string ####

URLs were originally not allowed to contain characters other than letters and numbers, so the Graph Search used to replace them by hexadecimal shortcodes: %20 for a space character, %28 and %29 for () brackets, %2D for a hyphen, %25 for the percent % sign. This is, for most cases, no longer necessary; Unicorn can resolve 

Search is not case-sensitive. Wildcard characters (i.e. Google's emp* to select "emperor" as well as "empress") have not been found yet. 

#### Data type selectors ####

The data type selector depends on the type of data you are looking for: 

* /users-named
* /pages-named
* /events-named
* /groups-named

And the weird group of keyword selectors - notice the underscore and "posts" rather than "stories":

* /keywords_posts

The /str method of selecting objects is not perfect, sometimes it messes up intersected queries. (See the [FAQ](FAQ-and-troubleshooting).) 

## The relations between objects ##

Relations may be symmetrical, like a facebook friendship, or asymmetrical, like the relation between employee and employer - /*OBJECT-ID*/employees/ (which selects user profiles), /*OBJECT-ID*/employers (which returns pages). 