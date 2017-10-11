
Basics (Graph API, NICHT auf Graph Search übertragbar?) 
- Nodes
- Edges
- Fields

# Nach Einsatzbereichen


## Zeitpunkte

/17/aug/2017/date-3/

## Zeiträume

???

## Orte suchen

Städte: In der Graph-Search-Maske "Stadt, Land" eingeben, zB "Berlin, Germany": Dann kommt die "Places"-Seite (Things-to-do-in-...), die auch die Nummer enthält. 

users-birth-place
residents (past/present) 
-
## Personen suchen

/search/str/[Suchstring]/users-named

## Gruppen suchen
 
groups-named (aber nicht groups-privacy-named)

In Gruppen suchen: als edge stories-in

## Seiten suchen

Die richtige Strategie für die Suche nach Arbeitgebern, Orten, ...


### Arbeitgeber

Hat den Vorteil, breit nach 

# Posts

stories-by (mit Person)
stories-topic (mit Schlagwort)
stories-keyword
stories-live
stories-public
stories-in

keywords_blended_posts (scheint stories-keyword/stories-public zu entsprechen)

Fundsachen

- Trunkierte Suche: Pages named „Identitär*“ funktioniert leider nicht. 

Die /STR/-Grammatik: z.B. /str/[suchwort]/pages-named/residents-near/past
/str/.../...-named/

Intersects mit str scheinen einfach nicht zuverlässig zu filtern (Beispiel: meine Posts im Social-Media-Fan-Club; mit /str/im%20hr/groups-named/stories-in/... geht es nicht, mit /101104523292730/stories-in/... geht es. Faustregel: str-Queries NUR als letzten Teilstring verwenden.

/union/ ist das Gegenstück zu intersect
Gibt es was mit „Punch“ unc „Crop“? https://www.facebook.com/Tribaloid/posts/547808695297226 




Intersect und Union kann man offenbar wie so eine Art Trenner benutzen; gefiltert wird nur nach dem letzten 
Eine (X OR Y) AND Z – Kombi: https://www.facebook.com/search/me/friends/union/100000083481034/friends/union/str/hamburg/pages-named/residents/intersect 
Der Trick mit der Arbeitgebersuche: Statt der WDR-Suche nach allen Arbeitgeber-Seiten mit WDR im Titel - /str/wdr/pages-named/employer/pages/intersect/ 
Schachtelung – mit intersect-2??? So viel ist klar: die Operatoren (Union, Intersect, ...?; aber auch: Deklaratoren wie date) bekommen über einen Bindestrich mit Nummer die Anzahl der Datenobjekte übergeben: 2017/8/6/date-3
 
NEGATIONEN/EXKLUSIONEN


Das Wörtchen „except“ statt intersect scheint nicht zu funktionieren


Verhältnis Graph API zu Graph Search: 
- API: /[node-id]/tagged_places
- Graph Search: /[node-id]/places-tagged
- Aus photos wird photos-by

Friends of Friends (of friends) geht mit /friends/friends(/friends): https://www.facebook.com/search/me/friends/friends/friends/friends/friends/friends/friends/friends/friends 

Glitches: 
facebook.com/str/stefanie%20faltus/users-named/photos-by ergibt nicht das Gleiche wie
facebook.com/100000395587015/photos-by

Ex-VOdafone-Mitarbeiter: 

str/Vodafone Deutschland/pages-named/employees/past/

...die auch über Vodafone posten (mit der ID): 

search/77691342723/employees/past/stories-by/77691342723/stories-topic/intersect/


# Offene Fragen

- Suche nach Veranstaltungen der AfD in München in dieser Woche
- Trunkierte Suche
- Negierte Suche
- Wozu dient intersect-2 -> vgl. https://thebalazs.com/2013/08/11/the_facebook_sourcing_tutorial_part1/ und 
- Datumsbereich?
- Wozu dient keywords_users?
- Wozu dienst stories-public?
- Wozu dient keywords_blended_posts
-  Leute, die an einem Event teilnehmen