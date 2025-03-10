[SUO-KIF for the beginner](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-for-the-beginner)
# Introduction
(ToDo: Complete this)
English has strange, non-standard items. Prepositions are a good example.

| Preposition    | Class    | SUMO Relation  |
| -------------- | -------- | -------------- |
| at, in, on     | location | location       |
| at, in, on     | time     | during         |
| for            | person   | destination    |
| for, through   | time     | duration       |
| with           | person   | agent          |
| with           | object   | instrument     |
| across         | path     | traverses      |
| within, into   | object   | properlyFills  |
| from           | object   | origin         |
| from           | time     | BeginFn        |
| through        | object   | traverses      |
| until          | time     | EndFn          |
| after          | time     | greaterThan    |
| before         | time     | lessThan       |


## The report is on the table.
```
(exists (?R ?T)
  (and
    (instance ?R Report)
    (instance ?T Table)
    (orientation ?R ?T On)))
```

## The boy is looking TOWARDS THE BEACH'
```
(exists (?BOY ?L ?B)
  (and
    (instance ?BOY Boy)
    (instance ?B ShoreArea)
    (instance ?L Looking)
    (agent ?L ?BOY)
    (destination ?L ?B)))
```

## From this window, the views are magnificent

Note: Place-origin : 'FROM THIS WINDOW, the views are magnificent'
– If someone is looking outside through a particular window (while inside) the views are great ● Looking at something causes pleasure?
– according to the speaker
Place-origin : 'FROM THIS WINDOW, the views are magnificent'
– If someone is looking outside through a
particular window (while
inside) the views are
great
– according to the speaker

(exists (?P ?S ?W ?V)
  (and
    (instance ?S Seeing)
    (instance ?P Human)
    (instance ?W Window)
    (instance ?V View)
    (agent ?S ?P)
    (causesProposition
      (agent ?S ?P)
      (attribute ?P Pleasure))
    (patient ?S ?V)
    (between ?P ?W ?V)))

## He ran through the field


## He ran through the field to the house


## He died because of the cold
This is ambiguous. Is "the cold" a disease? Or is it the weather?

## He did it to save himself

## She told me about her friend
Referring


## The soldiers came with their girlfriends


## They bombed Baghdad with missiles


## He turned on the heater for Linda
Benefactive


## He appeared on the news, speaking for the state department
Substitute.

## The government reacted with caution.
```
(exists (?G ?P)
  (and
    (instance ?G Government)
    (instance ?P Process)
    (agent ?P ?G)
    (manner ?P Caution)))
```

This is an example where more context is needed. They reacted with caution to something. Which means they didn't do something they could have done that would be extreme or negative.

## I tell you this as a friend.
Implies that the message will be hard for the listener.

## Fabrics are sold by the METRE
```
(=>
  (and
    (instance ?F Fabric)
    (instance ?S Selling)
    (objectTransferred ?S ?F)
    (measure ?F (MeasureFn ?N SquareMeter)))
  (instance ?N Integer))
```

But not any fabric, just fabrics in this context, and probably since fabric
can be cut to any length it’s probably that it’s just priced by the meter
of length, for a given standard width, and it’s really that the price is for a
linear meter in that width.

## Columbia was a young city compared to venerable Charleston.


## He only sees her at Christmas and Easter.
Also implies that there is a time when he sees her at a given Christmas or Easter


## Felix bought too many onions.
```
(exists (?A ?BUY ?C ?N)
 (and
 (instance ?BUY Buying)
 (agent ?BUY Felix)
 (patient ?BUY ?C)
 (instance ?C Collection)
 (memberCount ?C ?N)
 (memberType ?C Onion)
 (desires ?A
 (exists (?C2 ?N2)
 (and
 (instance ?C2 Collection)
 (memberCount ?C2 ?N2)
 (memberType ?C2 Onion)
 (greaterThan ?N ?N2)))))) 
```
## Joan ran way up the hill.
```
(exists (?H ?R)
 (and
 (instance ?H Hill)
 (instance ?R Running)
 (path ?R ?P)
 (distanceOnPath ?P
 (MeasureFn ?U ?N))
 (agent ?R Joan)
 …))
```
But what is "way up"?
More than halfway to the peak?

## Kim is six feet tall.
```
(height Kim
  (MeasureFn 6 FootLength))
```
.. but in English we often use approximations. What if Kim is actually 5'10", but the speaker is estimating.

##