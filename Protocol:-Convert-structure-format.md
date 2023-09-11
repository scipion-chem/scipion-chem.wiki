# Convert structure format
This protocol extracts the ligand from a complex pdb.

***

## Parameters
### Tab: Input
#### General parameters
* **Input object**: Input object to convert. Can be of several types:
  1. Small molecules: The allowed formats are pdb, cif, mol2, sdf and smi.
  2. Target structure: The allowed format are pdb or cif.
  3. MDSystem: Any system with a system file and trajectory file that mdtraj can read.

#### Output parameters
* **Output format**: [Available when: Input object is of type `Small molecules`] Output format for the converted molecules.
  * Options:
      1. PDB
      2. Mol2
      3. SDF
      4. Smiles
* **Convert using**: [Available when: Input object is of type `Small molecules`] Whether to convert the input molecules using RDKit or OpenBabel.
  * Options:
      1. RDKit
      2. OpenBabel
* **Output format**: [Available when: Input object is of type `Atomic structure`] Format of the output file.
  * Options:
      1. PDB
      2. cif

***

## Tests
This protocol has an integrated test that can be run using the following command:

`scipion3 tests pwchem.tests.tests_general.TestConverter`