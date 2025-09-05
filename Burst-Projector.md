## Projector Theoretical Framework

## Projector Classes

Determine the burst-level scope (```bscope```), based on pauses and the number of pause bursts (*P-Bursts*):
* ```UNI_PBURST```: The TS starts and ends with a pause above threshold (the transformation builds a *P-Burst*).
* ```IN_PBURST```: Either preceding or following pause is above threshold.
* ```CROSS_PBURST```: Transformation spans across two *P-Bursts*.
* ```MULTI_PBURST```: Transformation spans more than two *P-Bursts*.
* ```NO_PBURST```: No pause above threshold detected (the transformation is an *R-Burst*).
* ```UNK```: Unknown scope.


## Projection of Burst Layer on Transformation Layer

TS attributes:
* ***burst-related scope*** of the TS (```bscope```)
* list of ***bursts*** or ***burst parts*** which result in the TS (```bursts```)