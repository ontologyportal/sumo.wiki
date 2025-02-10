
# Basic Statements
“The 82nd Airborne is a military unit”

`(instance The82ndAirborne MilitaryUnit)`


## And, Or and Not

“The class of all Person(s) is a subclass of the class of all animals.”

`(subclass Person Animal)`

***

“Kofi Annan is a human and
he occupies the position of Secretary General at the United Nations.”
`
(and
 (instance KofiAnnan Human)
 (occupiesPosition KofiAnnan SecretaryGeneral UnitedNations))`



# Time

```
TimeMeasure
     TimePosition
          TimeInterval
              Holiday
              AnteMeridiem
              PostMeridiem
...
```

TemporalRelation (see James Allen's interval algebra)
```
earlier
meetsTemporally
overlapsTemporally
starts
during
finishes
equal
...
```

SpatialRelation
```
(not (connected ?X ?Y))
meetsSpatially
overlapsSpatially
contains
...
```

Points
```
before
beforeOrEqual
temporallyBetween
temporallyBetweenOrEqual
TimeIntervalFn 
Epoch
Midnight
Noon
...
```

"Now" has no decontextualized meaning that can be captured in an ontology. It is a "diectic" expression (like "here", "there" etc). This is an instance of a common word that doesn't have an equivalent in an ontology.


Calendar
```
(YearFn 2007) - a class with only one member
(MonthFn January ?Y) - a class with many members
(MonthFn January (YearFn 2007)) - a class with only one member
(SecondFn 10 (MinuteFn 20 (HoursFn 12 (DayFn 7 (MonthFn March ?X))))) the class of all seconds on 12:20:10 on March 7
```


## Time examples

John kicked the ball on Tuesday.
```
(exists (?K ?J ?B ?T)
  (and
    (instance ?J Human)
    (names ?J "John")
    (instance ?K Kicking)
    (agent ?K ?J)
    (instance ?T Tuesday)
    (during (WhenFn ?K) ?T)))
```

Mary graduated on May 5, 2012.

```
(exists (?G ?M ?D)
  (and
    (instance ?G Graduation)
    (instance ?M Woman)
    (names ?M "Mary")
    (patient ?G ?M)
    (instance ?D (DayFn 7 (MonthFn March (YearFn 2007))))
    (during (WhenFn ?G) ?D)))
```


Bill was fired after he robbed the bank.
```
(exists (?H ?F ?R ?B)
  (and
    (instance ?H Human)
    (names "Bill" ?H)
    (instance ?F Firing)
    (patient ?F ?H)
    (instance ?R Robbing)
    (agent ?R ?H)
    (instance ?B Bank)
    (origin ?R ?B)
    (before
      (EndFn (WhenFn ?R))
      (BeginFn (WhenFn ?F)) )))
```