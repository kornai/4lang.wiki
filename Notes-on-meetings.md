# Notes on meetings

## Universal dependencies

### Core dependents of clausal predicates
* nsubj csubj nsubjpass csubjpass `1, AGT`
* dobj ccomp xcomp `2, PAT`
* iobj `DAT`. If the clausal predicate does not have a `DAT`, insert a (binary) `TO`

### Non-core dependents of clausal predicates
* nmod advcl advmod neg `0`

### Special clausal dependents
* vocative discourse expl -- as a baseline, `0`
* aux auxpass cop punct `0`
* mark 
  * if the head is contentful, _Forces engaged in fighting after insurgents attacked_ `engage <-1- after -2-> attack`
  * else _He says that you like to swim_ `say -2-> swim` (`1` comes from the dobj)

### Noun dependents 
* relational nouns (occasion `=TO`, duty `=POSS`)
* nummod nmod acl amod det neg `0`
* appos _Sam , my brother , arrived_ `sam <-0-> brother`

### Case-marking, prepositions, possessive
* case (see section _intermediate representations_)

### Coordination, Compounding and unanalyzed
* use Enhanced Representation
* conj cc compound mwe goeswith name foreign -- drop the relation
* punct -- drop the dependent

### Loose joining relations
* do not handle

## Roles and cases (9 Feb)

phenomena we want to give more or less account of
* reducing ditransitives to binary predicates
* verb classes (motion, psych; Levin, Dowty, Vendler; unaccusative)
* arguments and adjuncts
* selectional restrictions
* [unaccusative_verb](https://en.wikipedia.org/wiki/Unaccusative_verb)s, ergative languages
* quirky case, `lang`uage `spec`ific component

task
* compute FrameNet frames from dict_to_4lang graphs, for an other language for with there is a relational parser and a FrameNet, e.g. Chinese  

further reading
* [Makrai (2014) Deep cases in the 4lang concept lexicon](http://hlt.bme.hu/en/publ/Makrai_2014)
* Kornai, Nemeskey, Recski (2016) Detecting optional arguments of verbs, paper/LREC16/Optional
* John Carroll and Ted Briscoe (1997) [Automatic Extraction of Subcategorization from Corpora](https://arxiv.org/pdf/cmp-lg/9702002)
* DAT say-type vs give-type is parallel to Schank's [(1972)?](http://www.sciencedirect.com/science/article/pii/0010028572900229) `NTRANS` AND `PTRANS`

## Event structure (bibliography)

* the approach we don't share: tense logic, time is parametrized by the real axis
[A Prioir](https://scholar.google.hu/scholar?q=Arthur+Prior&btnG=&hl=en&as_sdt=0%2C5&as_vis=1), [Tim Fernando](https://scholar.google.hu/scholar?client=ubuntu&hs=vaK&channel=fs&biw=1528&bih=823&bav=on.2,or.r_cp.&bvm=bv.113034660,d.ZWU&um=1&ie=UTF-8&lr&q=related:bwl39txY5-MiRM:scholar.google.com/)
* Hans Reichenbach philosopher [wikipedia](https://en.wikipedia.org/wiki/Hans_Reichenbach)
* B Partee: Nominal and temporal anaphora [springer](http://www.springerlink.com/index/G10671VLKW536812.pdf)
* P Kiparsky (1968) Tense and mood in Indo-European syntax [JSTOR](http://www.jstor.org/stable/25000312)
* A Timberlake et al  eds (1985) The Scope of Slavic Aspect [JSTOR](www.jstor.org/stable/414794)
* Vendler Zéno (1957) [Verbs and times](semantics.uchicago.edu/kennedy/classes/s07/events/vendler57.pdf)
* [aspect vs Aktionsart](http://www.lingforum.com/forum/viewtopic.php?t=5380&sid=67def3c294a3dd29f95afaae183b6356)

## Representation (19 Jan 2016)

In theory, the `4lang` representation system has three (interrelated) formalisms:

* logical formulae ((linear) strings)
* graph (good for visualizaton)
* Eilenberg machines with partitions (operators. But it is not clear, how Eilenberg machines frame our grasp of semantics.)

In graph terms, 4-lang is a semantic network with labeled nodes and edges. Node labels range over the whole vocabulary, edge labels are 0, 1, or 2. The label of a node that has a 2-labelled out-edge is a _binary predicate_. 
A set of primitive nodes (nodes that don't have to be expanded with their defining graphs, e.g. cause, has, after, lack) have to be listed in a separate resource.

### Graph frameworks

- Hyperedge Replacement Grammar
  - "Graph parsing with s-graph grammars" (J. Groschwitz, A. Koller, C. Teichmann), Proc. ACL, 2015.
  - "A Synchronous Hyperedge Replacement Grammar based approach for AMR parsing" (X. Peng, L. Song, and D. Gildea), Proc. CoNLL, 2015.
  - "Parsing Graphs with Hyperedge Replacement Grammars," (D. Chiang, J. Andreas, D. Bauer, K. M. Hermann, B. Jones, and K. Knight), Proc. ACL, 2013.
- unification
  - HPSG
  - `PATR` [Pereira, F. and S. Shieber (1984)](http://www.aclweb.org/anthology/P84-1027) The Semantics of Grammar Formalisms Seen as Computer Languages
  - in logical formulas: JA Robinson (1965) A Machine-Oriented Logic Based on the Resolution Principle

### Intermediate representations

* a path of 0-edges means that all the nodes along the path can be unified (substituted in the first one)
* similarly, as soon as we have `attack <-1- PAT -2-> dragon`, this subgraph can be replaced by `attack -2-> dragon`. Edge labels 1 and 2 correspond to deep cases AGT and PAT resp.