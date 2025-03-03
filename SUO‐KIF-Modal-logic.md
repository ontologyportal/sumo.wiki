[SUO-KIF for the beginner](https://github.com/ontologyportal/sumo/wiki/SUO%E2%80%90KIF-Examples-for-the-beginner)
# Introduction
Credited to Saul Kripke – (Kripke, S. A. A completeness theorem in modal logic. Journal of Symbolic Logic 24, 1 (1959), 1–14.)

A way to talk about formulas
*  Originally just two operators: “It is possible that…” “It is necessary that...”

Since then, Modal logics covers things like:

* Deontic Logic (It is obligitory that ..., It is permitted that ..., It is forbidden that ...)
* Temporal Logic (It will always be the case that ..., It will be the case that..., It was the case that ...
* Doxastic Logic (x believes that ...)
* Epistemic Logic (x knows that ...)

In FOL there's only one 'world' In modal logic, we have a set of worlds and statements can be true in one world and not another.

* Necessary of X means that X is true in all worlds
* Possible of X means that X is true in some world

## modalAttribute
Relates a Formula to a NormativeAttribute

AlethicAttribute
  Possibility
  Necessity
DeonticAttribute
  Ally
  LegislativeBill
  InternationalLaw
  Illegal
  Legal
  Permission
  Obligation
  Law
  Prohibition
ProbabilityAttribute
  Likely
  Unlikely

# General examples

## John Smith believes that Thomas Edison wrote the book Harry Potter Scorcers Stone
```
(believes JohnSmith
  (authors ThomasEdison HarryPotterSorcerersStone))
```

## If a device is damaged, then it can't fulfill it's purpose.
* modalAttribute relates a Formula to a NormativeAttribute
```
(=>
  (and
    (attribute ?D DevicedDamaged)
    (hasPurpose ?D ?F))
  (not
    (modalAttribute ?F Possibility))))
```