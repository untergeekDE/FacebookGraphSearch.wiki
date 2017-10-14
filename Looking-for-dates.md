## Usage ##

/search/*DATE-ID*/date/ 

selects objects that are associated with that date. 

Sometimes, it takes more than one date descriptor to select a date - in that case, you have to tell Graph Search how many parameters your date contains by an addendum stating the number of parameters: 

/search/june/2016/date-2
/search/may/5/2017/date-3

If you like to select, for example, an event by date, you have to declare it as events - *see: [Looking for events](Looking-for-events)* and *[Looking for stories](Looking-for-stories)*

/search/this-week/date/events

## Date ranges ##

tbd

## Date descriptors ##

These date descriptors are allowed: 
* year - /2017/date
* day - /21/date/
* This week/month/year - /this-month/date
* Last week/month/year - /last-year/date
* Next week/month/year - /next-year/date
* Last, this, next day - /yesterday/date, /today/date, /tomorrow/date
* In the past - /in-past/date
* In the future - /in-future/date
* Recently - /recent/date