# Theoretical Framework

## Main Concepts

The main theoretical concepts building the Sentence Layer are:

* ***text unit*** represented in the code as ```class Textunit```, generated with the ```run()``` method of the ```class TextunitFactory```
* ***sentence history*** 
* ***sentence histories***

See [Key Terms and Their Definitions](https://github.com/mulasik/wta/blob/main/README.md#key-terms-and-their-definitions) for detailed definitions of the terms *transforming sequence*, *TPSF*, and *text history*.

## Layers Projection

The Transformation and Burst Layers are projected on the Sentence Layer at a later processing stage. 



See [Key Terms and Their Definitions](https://github.com/mulasik/wta/blob/main/README.md#key-terms-and-their-definitions) for detailed definitions of the terms *segments* and *bursts*.

***
# Classes

## ```class TextunitFactory```
## ```class Textunit``` (@dataclass)
## ```class Spsf``` (@dataclass)
## ```class ScopeClassifier```
## ```class SentenceHistoryFactory```
## ```class SentenceHistory``` (@dataclass)
## ```class SegmentFactory```
## ```class Segment``` (@dataclass)
## ```class OperationClassifier```