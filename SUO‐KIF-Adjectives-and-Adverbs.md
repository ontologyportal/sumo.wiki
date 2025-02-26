[SUO-KIF for the beginner](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-Examples-for-the-beginner)

# Introduction to Adjectives and Adverbs
## Adjectives
Modifiers on nouns (i.e., tall, thin, bright...)
Comparatives and superlatives
* Tall, taller, tallest

Orderings
* (Moron), dull, average, smart, bright, brilliant, (genius)?


SUMO has attribute (relation) and Attribute (term)

## Adverbs
Modifiers on a verb (i.e. quickly, slowly)

### Relative Representation
"John is tall" is almost meaningless, but maybe we have a default context for all classes? John is 6 feet tall is tall for a ten year old boy, but short for a professional basketball player.

The challenge is to give a completely decontextualized description.

Tall is not an attribute of "boy", but rather a relationship to the set of similar entities referred to in that context.

This is an active area of research, how best to formalize these types of statements.


#Examples
## Timmy is tall.
```
(exists (?T ?A)
 (and
 (instance ?T Boy)
 (attribute ?T ?A)
 (instance ?A SubjectiveAssessmentAttribute)))
(instance Tall SubjectiveAssessmentAttribute)
(exists (?T ?A)
 (and
 (instance ?T Boy)
 (attribute ?T ?A)
 (instance ?A Tall)))
```

