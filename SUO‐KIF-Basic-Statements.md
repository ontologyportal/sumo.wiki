[SUO-KIF for the beginner](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-for-the-beginner)
# Basic Statements
To refer to a specific entity, then use `instance`.

“The 82nd Airborne is a military unit”

`(instance The82ndAirborne MilitaryUnit)`

"That dog Fido"

`(instance Fido Dog)`


## Classes and subclasses
When referring to a class of entities, not individually, use `subclass`

“The class of all Person(s) is a subclass of the class of all animals.”

`(subclass Person Animal)`


"Bears are Mammals"

`(subclass Bear Mammal)`


***

“Kofi Annan is a human and
he occupies the position of Secretary General at the United Nations.”
```
(and
 (instance KofiAnnan Human)
 (occupiesPosition KofiAnnan SecretaryGeneral UnitedNations))
```


# Implications
Almost all inferences can be phrased in the form "If this is true, then that is true".  Sometimes it is obvious that there is an implication in an English sentence.

* "If McDonalds is open, then they are selling hamburgers."
* "If pigs fly, then my girlfriend will marry me."

Translating to pseudocode:
```
(=> <McDonalds is open> <McDonalds is selling hamburgers>)
(=> 
    <Pigs fly> 
    <My girlfriend will marry me>)
```
In these examples, <McDonalds is open> and <Pigs fly> are called the **ANTECEDENT**. The propositions <McDonalds is selling hamburgers> and <My girlfriend will marry me> are called **CONSEQUENT**.


Sometimes it is not as obvious that there is a sentence contains an implication. Rephrasing can help. For example,

``All men are mortal``

Can be re-pharased:

``If there is a man, that man is mortal.``

and written in pseudo-SUO-KIF as 

`
(=>
    <There is a man>
    <The man is mortal>)
`

The full SUO-KIF would be 

```
(=>
   (instance ?H Man)
   (attribute ?H Mortal))
```