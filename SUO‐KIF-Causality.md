[SUO-KIF for the beginner](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-Examples-for-the-beginner)

Three relationships that are used in causality

```
(causes Process1 Process2), An instance of Process1 is the cause of an instance of Process2
(causesSubclass Process1 Process2), Process1 as a class is frequently the cause of Process2 as a class
(causesProposition Formula1 Formula2), If Formula2 occurred, then Formula1 is the likely cause of Formula2 
```



# General examples
## Soil erosion is generally the cause of siltation.
```
(causesSubclass SoilErosion Siltation)
```
## High blood pressure causes strokes
```
(causesProposition
  (and 
    (instance ?H Human)
    (attribute ?H HighBloodPressure))
  (exists (?S)
    (and
      (instance ?S Stroke)
      (experiencer ?S ?H)))
```

## The broken pipe caused water damage to the house
```
(exists (?PIPE ?PIPEDAMAGE ?HOUSE ?LEAK ?HOUSEDAMAGE)
  (and
    (instance ?PIPE Pipeline)
    (instance ?PIPEDAMAGE Damaging)
    (patient ?PIPEDAMAGE ?PIPE)
    (instance ?HOUSE House)
    (instance ?HOUSEDAMAGE Damaging)
    (patient ?HOUSEDAMAGE ?HOUSE)
    (instance ?LEAK LiquidMOtion)
    (origin ?LEAK ?PIPE)
    (orientation ?PIPE ?HOUSE Inside)
    (causes ?PIPEDAMAGE ?LEAK)
    (causes ?LEAK ?HOUSEDAMAGE)))
```

## Heating the water while in Denver to 203 degrees caused it to boil


