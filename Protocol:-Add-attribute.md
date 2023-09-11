# Add attribute
This protocol extracts the ligand from a complex pdb.

***

## Parameters
### Tab: Input
#### Attribute parameters
* **Attribute name**: Name of the new attribute of the set.
* **Attribute type**: (_Advanced_, Default=`String`) Type of the attribute to add.
  * Options:
      1. String.
      2. Integer.
      3. Float.

#### Input parameters
* **Input to label**: (Default=`Object`) Whether to add the attribute to the input object or to the items inside it (in case it is a set).
  * Options:
      1. Object: Add attribute to the input object.
      2. Items: Add attribute to the items inside input object (only works if input object is a set).
* **Input object**: [Available when: Input to label = `Object`] Object to label with a new attribute.
* **Attribute value**: [Available when: Input to label = `Object`] Value of the new attribute of the object.
* **Input set**: [Available when: Input to label = `Integer`] Set containing the items you want to label with a new attribute.
* **Mapping key**: [Available when: Input to label = `Integer`] Key of each item attribute to map the correspondance. E.g: use the item ID to select the new attribute value for each item.
* **Map attribute file**: [Available when: Input to label = `Integer`] File containing the mapping of the items to the attribute values. It must be a csv file where each line contains the "key, value".

***

## Execution requirements
This protocol has the following conditions to be able to run:
* If Input to label is `Items`, all the items inside the input set must have the given `Mapping key`.

***

## Tests
This protocol has an integrated test that can be run using the following command:

`scipion3 tests pwchem.tests.tests_attributes.TestAddAttribute`