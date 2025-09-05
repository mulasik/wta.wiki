# Theoretical Framework

**Projecting Sentence Layer on Transformation Layer**

As a result a projection from ***Sentence Layer*** on ***Transformation Layer***, the ***TPSFs*** and the ***TSs*** are enriched with sentence-related data:
* the TPSFs are segmented into ***text units*** 
* the ***sentence-level scope*** of the TSs is defined
* the TSs are split into ***text unit transforming sequences***

The main concepts developed to reflect this transformation are:
* ***text units*** building the TPSF
* ***SPSFs***: ***sentences*** and ***sentence candidates*** (subcategories of text units)
* ***interspaces***: ***sentence interspaces*** and ***paragraph interspaces*** (subcategories of text units)
* ***sentence-related scope*** of the TS
* ***transforming sequence structure*** which reflects text units impacted by the TS
* ***text unit transforming sequences*** associated with the impacted text units

See [Key Terms and Their Definitions](https://github.com/mulasik/wta/blob/main/README.md#key-terms-and-their-definitions) for detailed definitions of the terms *text unit*, *SPSFs*, *sentences* and *sentence candidates*, *interspaces*, *sentence interspaces* and *paragraph interspaces*, *sentence-related scope*, *transforming sequence structure*, and  *text unit transforming sequence*.

**Projecting Sentence Layer on Burst Layer**

*Under construction...*

# Classes

## ```class SenTransProjector```

The ```class SenTransProjector``` projects a sentence layer onto a transformation layer. It orchestrates the process of mapping sentence-level structures to transformation-level representations.

The projection process involves:
1. Extracting current, previous, and deleted text units.
2. Classifying the scope of the transformation sentence with respect to sentences.
3. Identifying the structure of the transforming sequence.

**Fields:**

* ```tpsf_id```: ID of the current TPSF
* ```tpsf_text```: Text content of the current TPSF.
* ```tsb```: Transformation sentence builder.
* ```prev_tpsf```: Previous TPSF, if any.
* ```tubs_current```: List of text units extracted from the current TPSF.
* ```deleted_tubs```: List of deleted text units.
* ```sscope```: Sentence scope classification result.
* ```structure```: Segments building the TS, each segment is associated with one text unit.
* ```replaced_structure```: List of replaced segments of the TS (only relevant for REPL transformations).

## ```class Textunit``` (immutable)

Represents an immutable text unit.

**Fields:**
- `tu_type`: Type of the text unit.
- `text`: Text content.
- `state`: State of the text unit in the pipeline.
- `startpos`: Start position in the text.
- `endpos`: End position in the text.
- `ts`: Segment associated with the text unit.
- `tpsf_id`: ID of the TPSF.

**Public Methods:**

`__str__() → str`

Returns a human-readable representation of the `Textunit`.

`to_dict() → TextUnitDict`

Converts the `Textunit` to a dictionary representation.

`to_json() → str` 

Serializes the `Textunit` to JSON.

`copy_to_builder() → TextUnitBuilder`

Creates a mutable `TextUnitBuilder` copy.

## ```TypedDict TextunitDict```

A dictionary representation of a ```Textunit```  instance.

```
class TextUnitDict(TypedDict):
    tu_type: str
    text: str
    state: str
    startpos: int
    endpos: int
    segment: SegmentDict|None
    tpsf_id: int
```

## `TypedDict TextunitsDict`  

A dictionary representation of a pair of text unit collections before and after transformation.

```
class TextUnitsDict(TypedDict):
    previous_textunits: list[TextUnitDict]
    current_textunits: list[TextUnitDict]
```

## `class TextunitBuilder` (Mutable)

Represents a mutable builder for creating or modifying `Textunit` instances.

**Fields:**
- `type`: Type of the text unit.
- `text`: Text content.
- `state`: Processing state.
- `startpos`: Start position.
- `endpos`: End position.
- `ts`: Segment of the TS associated with the given text unit, if any.
- `tpsf_id`: Transformation sentence fragment ID.

**Public Methods:**

`set_state(state: str)`

Sets the state of the text unit.

`set_tpsf_id(tpsf_id: int)`

Assigns TPSF id to the text unit.

`set_startpos(startpos: int)`

Sets the start position.

`set_endpos(endpos: int)`

Sets the end position.

`set_ts(segment: Segment or None)`

Assigns text unit transforming sequence to the text unit (it is a segment of the TS).

`copy_with_text(new_text: str) → Self`

Returns a copy with new text.

`copy_with_appended_text(to_add: str) → Self`

Returns a copy with appended text.

`to_text_unit() → Textunit`

Converts the builder to an immutable `Textunit`. Raises `RuntimeError` if required fields are missing.

## ```class TextunitFactory```

`TextunitFactory` is a factory class for generating and managing **TextUnitBuilder** instances. 

**Public Methods:**

```
run(
    revision_id, 
    tpsf_text, 
    tsb, 
    prev_tpsf, 
    replaced_text, 
    settings
) -> tuple[list[TextUnitBuilder], list[TextUnitBuilder], list[TextUnitBuilder]]
```

Generates a list of current, previous, and deleted text units.

Description:

* Splits input text into sentences using the NLP model.
* Transforms the sentences extracted by the NLP model into text units of a corresponding type. All text unit types are listed in the ```class TUTypes``` in the module ```names.py```.
* Assigns states to text units. All states are listed in the ```class TUStates``` in the module ```names.py```.
* Assigns TPSF ID to each text unit.
* Detects merges and splits of text units.
* Ensures proper segmentation consistency.


## ```class SScopeClassifier```

`SScopeClassifier` is a utility class responsible for classifying the **sentence-level scope (SScope)** of a transforming sequence based on its relationship with impacted text units. It helps determine how a transformation affects surrounding sentences or sentence candidates.

**Public Methods:**

```
run(
   ts_text: str,
   ts_label: str,
   textunits: list[TextUnitBuilder],
   deleted_tus: list[TextUnitBuilder],
) -> str
```

Determines the sentence scope classification of a transformation sequence.


## ```class Segment``` (immutable)

`Segment` represents a subsequence extracted from a transformation sequence associated to one text unit.

**Fields:**

* `text`: Text content of the segment.
* `segment_type`: Type/category of the segment (e.g., sentence, word, clause).
* `startpos`: Absolute starting position in the source text.
* `endpos`: Absolute ending position in the source text.
* `relative_startpos`: Position relative to the transformation sequence start.
* `relative_endpos`: Position relative to the transformation sequence end.
* `preceding_pause`: Duration of the pause before this segment (if applicable).
* `following_pause`: Duration of the pause after this segment (if applicable).

**Public Methods:**

`set_following_pause(following_pause)`

Updates the following pause of the segment.

`to_dict()`

Converts the segment into a serializable dictionary format.

`__str__()`

Returns a detailed string representation of the segment.

## `TypedDict SegmentDict ` 

```
class SegmentDict(TypedDict):
    text: str
    segment_type: str
    startpos: int | None
    endpos: int | None
    relative_startpos: int | None
    relative_endpos: int | None
    preceding_pause: float | None
    following_pause: float | None
```

## ```class SegmentFactory```

The `SegmentFactory` and its specialized subclasses (`DelTSSegmenter` and `ReplTSSegmenter`) are responsible for generating `Segment` objects from transforming sequences and text units.

Segments are generated by mapping transforming sequences (TS) to text units (TU) within a defined sentence scope (SScope). Warnings are raised when:
* The number of generated segments does not match impacted sentence-like TUs.
* A cross-sentence or multi-sentence transformation violates expected segmentation rules.

**Fields:**

- `tpsf_id` — Identifier of the TPSF to which this segmentation belongs.
- `tpsf_text` — Current text of the TPSF.
- `ts` — Transforming sequence defining the text change.
- `sscope` — Sentence scope of the transformation (`SEN`, `IN_SEN`, `CROSS_SEN`, etc.).
- `textunits` — Current text units in the TPSF.
- `impacted_tus_prev` — Impacted text units from the previous TPSF.
- `prev_tpsf_text` — Previous TPSF text (if applicable).
- `impacted_tus` — List of text units from `textunits` whose state is one of:
  - `TUState.MOD`
  - `TUState.NEW`
  - `TUState.MER`
  - `TUState.SPLIT`
- `spsfs` — List of text units from `textunits` where `tu_type` is:
  - `TUTypes.SEN`
  - `TUTypes.SEC`
- `impacted_spsfs_prev` — List of previous impacted text units (`impacted_tus_prev`) where `tu_type` is:
  - `TUTypes.SEN`
  - `TUTypes.SEC`
- `modified_spsfs` — Subset of `spsfs` whose state is one of:
  - `TUState.MOD`
  - `TUState.MER`
  - `TUState.SPLIT`
- `new_spsfs` — Subset of `spsfs` whose state is:
  - `TUState.NEW`
- `impacted_spsfs` — Combination of:
  - `self.modified_spsfs`
  - `self.new_spsfs`

**Public Methods:**

`run() -> list[Segment]`

Generates a list of segments corresponding to the impacted text units.

## `class DelTSSegmenter`

Specialized segmenter for deletion operations (DEL, MID). It inherits from `SegmentFactory` but uses previous TPSF state to extract segments that are being removed.

**Public Methods:**

`run() -> list[Segment]`

Generates segments for deleted text based on the previous TPSF state.

## `class ReplTSSegmenter`

Specialized segmenter for replacement operations. Handles both the newly inserted text and the text being replaced.

`run() -> list[Segment]`

Generates segments for the replacement result (produced text).