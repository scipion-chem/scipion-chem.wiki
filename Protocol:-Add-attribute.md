# This page is in WIP state
# Add attribute
This protocol extracts the ligand from a complex pdb.

***

## Parameters
### Tab: Input
#### Attribute parameters
* **Attribute name**: Name of the new attribute of the set.
* **Attribute type**: (_Advanced_) Type of the attribute to add.
  * Options:
      1. String.
      2. Integer.
      3. Float.

#### Input parameters
* **Input to label**: Whether to add the attribute to the input object or to the items inside it (in case it is a set).
  * Options:
      1. Object: Add attribute to the input object.
      2. Items: Add attribute to the items inside input object (only works if input object is a set).
* **Input object**: [Available when: Input to label = Object] Object to label with a new attribute.