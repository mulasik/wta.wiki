# Theoretical Framework

## Main Concepts

The Transformation Layer is the first layer generated in the processing pipeline. Its main theoretical concepts are:

* ***transforming sequence*** represented in the code as ```class TS```. Objects of type ```TS```are generated with the ```run()``` method of the class ```class TSFactory```
* ***TPSF*** represented in the code as ```class TPSF```. Objects of type ```TPSF```are generated with the ```run()``` method of the class ```class TPSFFactory```
* ***text history*** which is a list of objects of type ```TPSF```. The list is collected by the ```run()``` method of the class ```class TPSFFactory```

See [Key Terms and Their Definitions](https://github.com/mulasik/wta/blob/main/README.md#key-terms-and-their-definitions) for detailed definitions of the terms *transforming sequence*, *TPSF*, and *text history*.

## Layers Projection

The Sentence and Burst Layers are projected on the Transformation Layer at a later processing stage. As a result the *transforming sequence* and the *TPSF* are enriched with further information:
* list of ***sentences*** or ***sentence segments*** building the TS (projection of the ***Sentence Layer*** on the Transformation Layer)
* list of ***bursts*** or ***burst parts*** which result in the TS (projection of the ***Burst Layer*** on the Transformation Layer)

See [Key Terms and Their Definitions](https://github.com/mulasik/wta/blob/main/README.md#key-terms-and-their-definitions) for detailed definitions of the terms *segments* and *bursts*.

# Classes

## ```class TS``` (@dataclass)

## ```class TSFactory```

## ```class Tpsf```

## ```class TpsfFactory```
