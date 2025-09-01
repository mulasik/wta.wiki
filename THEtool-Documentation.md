# Main Classes and Terms

## Preprocessing Step

The preprocessing step is not reflected in the theoretical framework. It merely consists in preparing the keystroke logs for proper downstream processing.

### class EventFactory

The EventFactory class is responsible for parsing keystroke log files (in either scriptlog_idfx, inputlog_idfx, or protext_csv formats) and transforming their events into strongly-typed Event objects. These events are used for generating actions, transforming sequences, and managing text history within the processing pipeline.

Supported Event Types:
* NavigationKeyboardEvent
* BDeletionKeyboardEvent (Backspace deletions)
* DDeletionKeyboardEvent (Delete key deletions)
* ProductionKeyboardEvent (Character insertions/productions)
* ReplacementEvent (Sequence replacement)

### class BaseEvent 

The BaseEvent class serves as the foundational class for representing keystroke events within the event processing pipeline. Each event stores its content, positional information, and sequential relationships to adjacent events. Subclasses extend this base class to represent specific event types such as keyboard production, deletion, navigation, and replacements.

This class also supports integration with an Action object (through to_action()), allowing events to be transformed into higher-level actions for downstream processing.

**Constructor**

```__init__(self, content: str, startpos: int, endpos: int | None) -> None```

* content (str): The textual content associated with the event.
* startpos (int): The starting position of the event in the text.
* endpos (int | None): The ending position of the event in the text (may be None for events without a defined end).

**Attributes**

* content: str – The text content related to the event.
* startpos: int – Index of the first character affected by the event.
* endpos: int | None – Index of the last character affected by the event (can be None).
* prev_evnt: BaseEvent | None – Reference to the preceding event (if available).
* next_evnt: BaseEvent | None – Reference to the succeeding event (if available).

### class ActionFactory
### class Action

##  Transformation Layer

### class TpsfFactory
### class TSFactory
### class TS (@dataclass)
### class SegmentFactory
### class Segment (@dataclass)

##  Sentence Layer

### class TextunitFactory
### class Textunit (@dataclass)
### class Spsf (@dataclass)
### class ScopeClassifier
### class SentenceHistoryFactory
### class SentenceHistory (@dataclass)
### class OperationClassifier

## Burst Layer

### class BurstFactory
### class Burst (@dataclass)
