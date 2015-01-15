# Default attribute tags.

This file contains the default ontology tag definitions, these offsets represent the default tags used in the objects comprising the ontology and the core objects of this library.<br />
Each entry is a definitions that holds the <em>global identifier</em> of the tag.

## INTERNAL OFFSETS
### Native identifier
`kTAG_NID` = `_id`

This offset is the <em>primary key</em> of all persistent objects, it doesn't have a specific data type and all objects must have it. This attribute is internal and it is not defined in the ontology.

### Class
`kTAG_CLASS` = `class`

This offset represents the *object class name*, this string is used to instantiate the correct object once loaded from a container. This attribute is internal and it is not defined in the ontology.

### Type
`kTAG_TYPE` = `type`

Data type: `kTYPE_STRING`

This offset represents a *type* or *category*, it must only be used as a key element of a structured property. It is a string which qualifies the structure or structure element. It is used in properties of type [`kTYPE_SHAPE`](#Shape) as the shape type indicator and in [`kTYPE_TYPED_LIST`](./Types#Typed list) properties to qualify the current element.