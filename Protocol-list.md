# This page is in WIP state
This plugin contains the following protocols:
## General
* **[Add Attribute](https://github.com/scipion-chem/scipion-chem/wiki/Protocol:-Add-attribute)**: Extract the ligand from a complex pdb.
* **Convert structure format**: Convert a set of input ligands or a protein structure to a specific file format.
* **Export csv**: Export a set as a csv.
* **Operate set**: Filter a set by a column value or keep just a few columns.

## Databases
* **Ligand fetching**: Perform the extraction of ligands that bind to a target protein in PDB database.
* **Import set of DatabaseIDs**: Import a set of databaseIDs from a text file with each ID in a line.
* **Small molecule identification**: Uses the PubChem search tools to identify the ligands from their SMILES. If no exact match is found, Tanimoto similarity check can also be performed. Info: https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest.
* **Uniprot crossref**: Extract cross references from uniprot.
* **ZINC filter**: Filter a set of small molecules by being in all selected catalogs of ZINC. See https://zinc15.docking.org/substances/subsets/.

## Sequences
* **Calculate conservation**: Calculates conservation over a set of sequence and adds it into the object.
* **Define sequence ROIs**: Defines a list of sequence ROIs, each of them from:

    1. A residue or range of residues
    2. A predefined variant
    3. One or several mutations
* **Define set of sequences**: Generates a SetOfSequences from AtomStructs, Sequences objects.
* **Extract sequences ROIs**: Extract SequenceROIs from attributes in a SequenceChem object.
* **Generates a set of sequence variants**: Generates a set of variants from a sequence and a list of mutations / variants.
* **Import sequence ROI**: Defines a set of sequence ROIs from a file containing those ROIs.
* **Import set of sequences**: Import a set of sequences either from a combined fasta or from multiple fasta files in a directory.
* **Import sequence variants**: Extract natural variants from uniprot or associates a mutation list to a sequence.
* **Map sequence ROIs**: Maps a set of SequenceROIs to their respective structure ROIs in an AtomStruct.
* **Multiple sequence alignment**: Runs multiple sequence alignment for a set of sequences.
* **Operate sequence ROIs**: Implements operations for several sets of sequence ROIs: union, intersection, difference...
* **Pairwise alignment**: Pairwise alignment using Clustal Omega.

## Virtual Drug Screening
* **ADME ligand filtering**: Performs the analysis of ADME (Absortion, Distribution, Metabolism, Excretion) properties. This filtering is particularly useful for testing compounds whose pharmacological properties/activity have already been proven. It is possible to analyze molecules in  mol, mol2, pdb, sdf and smi format.
* **Calculate SASA**: Calculate SASA of an AtomStruct.
* **Consensus docking**: Executes the consensus on the sets of SmallMolecules. The poses of the different molecules are clustered with respect to their RMSD.
* **Consensus structural ROIs**: Executes the consensus on the sets of pockets.
* **Define structural ROIs**: Defines a set of structural ROIs from a set of coordinates / residues / predocked ligands.
* **Draw small molecules**: Defines a set of small molecules drawing them using JChemPaint.
* **Extract Ligand from structure**: Extracts the ligand from a complex pdb. Smiles (.smi), SDF (.sdf), Tripos Mol2 (.mol2), Maestro (.mae, .maegz), PDB blocks (.pdb) are accepted.
* **Ligand filtering**: Filters a set of ligands by some user defined attributes: forbidden / necessary atom types, max/min size...
* **Fingerprint filtering**: Perform 2D molecular descriptors comparison between a set of molecules in smi, sdf, pdb, mol or mol2 format and a target molecule. Fingerprints are calculated for all compounds (MACCS or Morgan) and compared through a similarity coeffciente which ranges from 0 (no similarity) to 1 (top similarity). It is possible to choose between Tanimoto and Dice coeffcient as similarity measures.
* **OBabel Ligand preparation**: Prepare a set of molecules for use in a docking program (for example, Rosetta DARC). Sets the partial atomic charges, generates low-energy conformers. This is done with OpenBabel.
* **ODDT descriptors docking**: Extracts the descriptors of docked ligands.
* **PAINS RDKit filtering**: Perform the PAINS search in molecules from smi, sdf, pdb, mol or mol2 file format. PAINS file can be uploaded and must have the following format: on each line, the first position is reserved for the PAINS molecule in SMART format, and the second position for the PAINS name, both elements must be space separated; or it can be used the predefined PAINS catalogue offered by the RDKit library.
* **Pharmacophore filtering**: Perform the filtering of a set of small molecules that match an input pharmacophore.
* **Pharmacophore generation**: Perform the construction of a consensus pharmacophore from a set of docked small molecules.
* **Pharmacophore modification**: Perform the modification of a pharmacophore. Allows to add, remove or modify its chemical features.
* **RDKit Ligand preparation**: Prepare a set of molecules for use in a docking program (for example, Rosetta DARC). Sets the partial atomic charges, generates low-energy conformers. This is done with OpenBabel.
* **Target preparation**: Prepare receptor by removing HETATM atoms, waters, keeping only specific chains...
* **RMSD docking**: Calculates the RMSD between a docked molecule and another molecule in the same receptor, either from an AtomStruct or a docked SetOfSmallMolecules.
* **ODDT score docking**: Executes the scoring of a set of molecules which have been previously docked.
* **Shape Distance filtering**: Performs shape filtering of a set of ligands by the calculation of Tanimoto and Protrude distances between a molecule in smi format and a query.