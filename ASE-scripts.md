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

## A more complicated case
Sometimes, one might wants to cut the crystal structure along some direction and then make the supercell. 
Below is an example of doing so.
```python
from ase.io import read, write
from ase import Atoms
from ase import geometry
from ase.build.supercells import make_supercell
import numpy as np

#Read structure from POSCAR, this is ase.atom object
struc = read('gra.vasp',format='vasp')

#make supercell here
P = np.array([[1,-1,0],[1,1,0],[0,0,1]])*2
gra1 = make_supercell(struc, P)

#After the lattice transformation
#the supercell might have unpleasant shape such as 
#[ 0, -1, 0]
#[ 1,  0, 0]
#[ 0,  0, 1]
#let's apply another transformation here

cell_par = gra1.get_cell_lengths_and_angles()
pos1 = gra1.get_scaled_positions()
cell1 = geometry.cell.cellpar_to_cell(cell_par)
gra1.set_cell(cell1)
gra1.set_scaled_positions(pos1)

#output in any format whichever you want
write('POSCAR',gra1, format='vasp')
```

_Tips:_
Since some codes are changing their file formats from time to time in the development stage, one has to check if it works before using it as the script. 