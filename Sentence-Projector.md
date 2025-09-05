# SenTransProjector

## Theoretical Framework

SenTransProjector is a component for projecting the ***Sentence Layer*** on the ***Transformation Layer***. As a result the Transformation Layer (the ***TPSFs*** and the ***TSs***) are enriched with sentence-related data:
* the TPSFs are segmented into ***text units*** 
* the ***sentence-level scope*** of the TSs is defined
* the TSs are split into ***segments***

The main concepts building the foundation of the SenTransProjector are:
* ***text units*** building the TPSF
* ***SPSFs***: ***sentences*** and ***sentence candidates***
* ***interspaces***: ***sentence interspaces*** and ***paragraph interspaces***
* ***sentence-related scope*** of the TS
* ***segments*** building the TS

## Classes

### ```class SenTransProjector```
### ```class Textunit``` (@dataclass)
### ```class TextunitFactory```
### ```class ScopeClassifier```
### ```class Segment``` (@dataclass)
### ```class SegmentFactory```


# SenBurstProjector

## Theoretical Framework

To be developed

## Classes

To be implemented