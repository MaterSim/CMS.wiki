ASE provides very convenient tool to manipulate the structures and convert them to different file formats.

## Supercell
Below is a python script to read the structure from gen format (used in DFTB+) and then make a 3*3*3 supercell in gen and vasp format.

```python
from ase.io import read, write

struc = read('h2o.gen',format='gen')
write('new.gen',struc*(3,3,3), format='gen')
write('POSCAR',struc*(3,3,3), format='vasp')
```
ASE could handle almost all file format in the major codes. 

For more information, please visit the following link:
https://wiki.fysik.dtu.dk/ase/ase/io/io.html 

_Tips:_
Since some codes are changing their file formats from time to time in the development stage, one has to check if it works before using it as the script. 