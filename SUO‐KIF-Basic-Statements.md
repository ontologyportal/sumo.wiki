[SUO-KIF for the beginner](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-for-the-beginner)
# Basic Statements
To refer to a specific entity, then use `instance`.

“The 82nd Airborne is a military unit”

`(instance The82ndAirborne MilitaryUnit)`

"That dog Fido"

`(instance Fido Dog)`

It is important to understand that ``Fido`` is just a label. If you wanted to explicitly say that the dog is named fido, then add the statement:

`(names "Fido" Fido)`

If we had more than one dog named Fido, then we would have some unique label, like Fido1 and Fido2, but both could have the same name.

### Variables
Variables are preceded with a '?' character. In the following statement,

`(instance ?MY_VARIABLE Dog)`

the term ?MY_VARIABLE is a variable. By convention, variables are all capitals.

## Quantifiers
In SUO-KIF, the universal quantifier is **forall** and the existential quantifier is **exists**. If there is no existential quantifier on a variable, then the universal quantifier is assumed. Thus,

`(instance ?D Dog)`

and

```
(forall (?D)
  (instance ?D Dog)
```
are equivalent statements. These statements means that EVERYTHING is a Dog (every house, car, supernova ... everything is a Dog). To say there exists a dog:

```
(exists (?D)
  (instance ?D Dog)
```

If there are more than one quantifier, then they are listed without commas, in any order. To say that "There is a dog named Fido and a dog named Roger.":

```
(exists (?FIDO ?ROGER)
  (and
    (instance ?FIDO Dog)
    (names "Fido" ?FIDO)
    (instance ?ROGER Dog)
    (names "Roger" "ROGER)))
```


## Classes and subclasses
When referring to a class of entities, not individually, use `subclass`

“The class of all Person(s) is a subclass of the class of all animals.”

`(subclass Person Animal)`


"Bears are Mammals"

`(subclass Bear Mammal)`


## Logic operations (and, or, not)

["I am not a cat"](https://www.youtube.com/watch?v=lGOofzZOyl8)

```
(not 
  (instance Me Cat))
```

“Kofi Annan is a human **and**
he occupies the position of Secretary General at the United Nations.”
```
(and
 (instance KofiAnnan Human)
 (occupiesPosition KofiAnnan SecretaryGeneral UnitedNations))
```

**or** is an inclusive or, meaning one or both of the operators are true.

"Alan is a student or a teacher (or both)"
```
(or
   (attribute Alan Student)
   (attribute Alan Teacher))
```

As an aside, we use the `attribute` relation not `instance`. This is because `Student` and `Teacher` are roles that a person can have. Alan would be defined as `(instance Alan Human)` elsewhere.


Note, there is no exclusive or natively in SUO-KIF (xor). To create an exclusive or, use the logic relation (a or b) and (not (a and b))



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
In these examples, `<McDonalds is open>` and `<Pigs fly>` are called the **ANTECEDENT**. The propositions `<McDonalds is selling hamburgers>` and `<My girlfriend will marry me>` are called **CONSEQUENT**.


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


# Predicates, Propositions, and Atoms, oh my!
The terms Predicate, Proposition, and Atom can be confusing. Adding to the confusion, the terminology is not standard across the field. For SUMO this is how the terms are defined:

> **Proposition** - A logic formula that is either true, or false.

> **Predicate** - A symbol that represents a property or a relation.

> **Atom** - A constant, a variable, or a function. They do not have a truth value.

For example, consider the relation father:

```
(father DarthVadar Luke)
```

In this example, the predicate is ```father```, the atoms are ```DarthVadar``` and ```Luke```, both of which are constant. Neither constant has a truth value. It doesn't make sense to say that ```Luke``` is True or False. The entire formula ```(father DarthVadar Luke)``` has a truth value, and is a proposition. In this case the formula is ****SPOILER****.

Functions return atoms, NOT proposition. For example, consider ```(SquareFn ?Number)```. This takes in a single number and returns its square. Now consider ```(even ?Number)```, which is true if the variable ?Number is even, and false if it is odd. ```SquareFn``` returns a number, which is neither true or false. ```even``` is true if the number is false.

```
(even 9) is false
(even 4) is true

(SquareFn 3) is the same as 9.
(SquareFn 2) is the same as 4. They are both atoms.

(even 9) is the same as (even (SquareFn 3))
(even 4) is the same as (even (SquareFn 2))

(even (SquareFn 3)) is false
(even (SquareFn 2)) is true
```






