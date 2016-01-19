# Representation (19 Jan 2016)

In theory, the `4lang` representation system has three interrelated formalisms:

* logical formulae ("linear" strings)
* graph (good for visualizaton)
* Eilenberg machines with partitions (operators)

In graph terms, 4-lang is a semantic network with labeled nodes and edges. Node labels range over the whole vocabulary, edge labels are 0, 1, or 2. The label of a node that has a 2-labelled out-edge is a _(primitive) binary predicate_. The set of binary predicates is restricted to a few lexical relations (CAUSE, HAS, etc.) and cases (like DAT). 

Deep cases...

* ...serve selectional restrictions
* ...play an important role in reducing ditransitives to binary predicates

## Intermediate representations

* a path of 0-edges means that all the nodes along the path can be unified (substituted in the first one)
* similarly, as soon as we have `attack <-1- PAT -2-> dragon`, this subgraph can be replaced by `attack -2-> dragon`. Edge labels 1 and 2 correspond to deep cases AGT and PAT resp.)

## Open questions

* How do Eilenberg machines frame our grasp of semantics?
* What are the names of the first two deep cases (NOM/AGT, ACC/PAT)? This is formally irrelevant, but has to be decided. How do we represent [unaccusative_verb](https://en.wikipedia.org/wiki/Unaccusative_verb)s?