# VASP POSCAR generator

[Open the example notebook](poscar_generator.ipynb) in Jupyter or Colab with Python 3.8+ and NumPy. Run the code cell in an empty working directory. It writes a file named POSCAR and overwrites any existing file with that name.

The example places Au and Cl 2.3 angstroms apart in a 12 angstrom cubic box. This is a format demonstration, not a relaxed crystal structure.

To adapt it, set the lattice vectors, symbols and counts, then supply one coordinate row per atom in species order. Use Direct for fractional coordinates or Cartesian for Cartesian coordinates. Check that the sum of the counts matches the number of rows before running.
