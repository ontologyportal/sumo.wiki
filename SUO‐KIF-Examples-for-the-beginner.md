# Chapters
## 1. [Time Examples](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-Time-examples)
## 2. [Causality](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-Causality)
## 3. [Units and Measures](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-Units-and-Measures)

# Basic Statements
“The 82nd Airborne is a military unit”

`(instance The82ndAirborne MilitaryUnit)`


## Classes and subclasses

“The class of all Person(s) is a subclass of the class of all animals.”

`(subclass Person Animal)`

***

“Kofi Annan is a human and
he occupies the position of Secretary General at the United Nations.”
`
(and
 (instance KofiAnnan Human)
 (occupiesPosition KofiAnnan SecretaryGeneral UnitedNations))`



