# Default attribute tags.

This file contains the default ontology tag definitions, these offsets represent the default tags used in the objects comprising the ontology and the core objects of this library.<br />
Each entry is a definitions that holds the <em>global identifier</em> of the tag.

## Internal offsets
| **Internal offsets**   | *define*           | *val*   | **Data type**    | **Description** |
| :--------------------- | :----------------- | :------ | :--------------: | :-------------- |
| **Native identifier**  | `kTAG_NID`         | `_id`   | -                | This offset is the *primary key* of all persistent objects, it doesn't have a specific data type and all objects must have it. This attribute is internal and it is not defined in the ontology. |
| **Class**              | `kTAG_CLASS`       | `class` | -                | This offset represents the *object class name*, this string is used to instantiate the correct object once loaded from a container. This attribute is internal and it is not defined in the ontology. |
| **Type**               | `kTAG_TYPE`        | `type`  | [`kTYPE_STRING`](./Types#String)   | This offset represents a *type* or *category*, it must only be used as a key element of a structured property. It is a string which qualifies the structure or structure element. It is used in properties of type [`kTYPE_SHAPE`](#Shape) as the shape type indicator and in [`kTYPE_TYPED_LIST`](./Types#Typed list) properties to qualify the current element. |
| **Language**           | `kTAG_LANGUAGE`    | `lang`  | [`kTYPE_STRING`](./Types#String)   | This tag holds a *string* which represents a specific *language name or code*, this tag is generally used as an element of a structure for indicating the element's language. It is a required element of properties of type [`kTYPE_LANGUAGE_STRING`](./Types#String list by language) and [`kTYPE_LANGUAGE_STRINGS`](./Types#Strings list by language). |
| **Text**               | `kTAG_TEXT`        | `text`  | [`kTYPE_STRING`](./Types#String)   | This tag holds a *string* which represents a *text* this tag is generally used as an element of a structure for indicating the element's text. It is a required element of properties of type [`kTYPE_LANGUAGE_STRING`](./Types#String list by language) and [`kTYPE_LANGUAGE_STRINGS`](./Types#Strings list by language). |
| **URL**                | `kTAG_URL`         | `url`   | [`kTYPE_URL`](./Types#Link)      | This tag holds a <em>string</em> which represents an *internet address*, this tag is generally used to hold an URL. |
| **Tag**                | `kTAG_TAG_REF`     | `tag`   | [`kTYPE_REF_TAG`](./Types#Tag reference)  | This tag holds a *string* which represents a reference to a tag, the latter's native identifier. |
| **Term**               | `kTAG_TERM_REF`    | `term`  | [`kTYPE_REF_TERM`](./Types#Term reference)  | This tag holds a *string* which represents a reference to a term, the latter's native identifier. |
| **Node**               | `kTAG_NODE_REF`    | `node`  | [`kTYPE_REF_NODE`](./Types#Node reference)  |
| **Edge**               | `kTAG_EDGE_REF`    | `edge`  | [`kTYPE_REF_EDGE`](./Types#Edge reference)  | This tag holds a *string* which represents a reference to an edge, the latter's native identifier. |