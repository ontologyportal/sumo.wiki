
Three relationships that are used in causality

```
(causes Process1 Process2), Process1 is the cause of Process2
(causesSubclass Process1 Process2), Process1 is frequently the cause of Process2
(causesProposition Formula1 Formula2), Formula1 causes Formula2 
```



# General examples
## Soil erosion is generally the cause of siltation.
```
(causesSubclass SoilErosion Siltation)
```
## High blood pressure causes strokes
```
(=>
  (and
    (instance ?HBP HighBloodPressure)
    (instance ?STROKE Stroke))
  (causesSubclass ?HBP ?STROKE))
```

## The broken pipe caused water damage to the house


## Heating the water while in Denver to 203 degrees caused it to boil


