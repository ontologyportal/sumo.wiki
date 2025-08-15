[SUO-KIF for the beginner](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-for-the-beginner)

# Processes
## Brief introduction to Davidsonian Semantics
Translating processes (sometimes called events) into logic is a longstanding philosophically debated problem. The way that SUMO handles events is heavily influenced by Davidsonian semantics. [This article has a good overview](https://www.coli.uni-saarland.de/courses/incsem-12/neodavidsonian.pdf) of Davidsonian semantics.

Davidsonian semantics is a solution to the problem of how to represent events in logic. Events themselves are thought of as entities.  For example, 

```
**Brutus stabbed Ceasar with a knife in the Theatre of Pompey**

Entities:
- _Stabbing_
- Brutus
- Ceasar
- Knife
- Theatre of Pompey
```

The entities that interact with the event are connected to the event through the idea of "Case Roles". The thing that causes the event to happen is often the "agent", the entity that the event is being done to is frequently the "patient". There are numerous different case roles, and it is worth [familiarizing oneself with them in SUMO](https://sigma.ontologyportal.org:8443/sigma/Browse.jsp?kb=SUMO&lang=EnglishLanguage&flang=SUO-KIF&term=CaseRole). The below is how the death of Ceasar could be formalized.

```
(and
  (instance DeathOfCeasar Stabbing)
  (agent DeathOfCeasar Brutus)
  (patient DeathOfCeasar Ceasar)
  (location DeathOfCeasar TheatreOfPompey)
  (instrument DeathOfCeasar Knife))
```

## John kicked the ball
Here there are three entities: **John**, **Ball**, and **Kicking**. The event is kicking. We tie the other entities to the event through case roles.

```
(exists (?J ?B ?K)
  (and
    (instance ?K Kicking)
    (instance ?J Human)
    (name "John" ?J)
    (instance ?B Ball)
    (agent ?K ?J)
    (patient ?K ?B)
```

