
# Input scripts:
 - substitute.py (perform chemical substitution on A and B sites)
 - run-calc-multi.py (automated calculation for all structures from the input file)
 - make_table.py (output the properties for each structure)
 - vasprun.py (auxiliary file needed by check_stability)

# Structure info
 - MPR.vasp (VASP POSCARs in concatenated format)
```
Ti1 Pb1 O3
1.0
3.861215 0.000000 0.000000
0.000000 3.861215 0.000000
0.000000 0.000000 4.627061
Ti Pb O
1 1 3
direct
0.500000 0.500000 0.520923 Ti
0.000000 0.000000 0.969212 Pb
0.500000 0.500000 0.142449 O
0.000000 0.500000 0.626658 O
0.500000 0.000000 0.626658 O
```
# Step 1, Perform chemical substitution
```
$ python3 substitute.py -f MPR.vasp 
```
This command will generate a new file called **all.vasp** which contains all structures in POSCAR format


# Step 2, Run calculation from master node
```
$ python3 run-calc-multi.py -f all.vasp 
2549  structures loaded
Creating new directory:  001-Al1Ag1O3
Creating new directory:  002-Ag1As1O3
Creating new directory:  003-Ag1Au1O3
Creating new directory:  004-Ag1B1O3
...

```
**Tip: you must run it with python3 command**
This command will 
- automatically load the structures from all.vasp, 
- for each structure, check if there exists a directory which stores the corresponding information. If yes, skip. Otherwise, create a new directory and perform vasp calculation (single point).

# Step 3, Run calculation in the computing node.
It is always better to run the calculation in the computing node via job scheduler.
```
[zhuqiang@mgt02 GeTe_HT_QZ]$ cat myrun 
#!/bin/bash
#BSUB -q normal
#BSUB -o out%J.txt
#BSUB -e error%J.txt
#BSUB -J GeTe
#BSUB -n 16
#BSUB -R "span[ptile=16]"
export OMP_NUM_THREADS=1
python3 run-calc-multi.py -f all.vasp # just copy the command here.
[zhuqiang@mgt02 GeTe_HT_QZ]$ bsub < myrun 
```

# Step 4, Analysis
While the calculation is running, you can always check the stability for the structures have been calculated.
```
[zhuqiang@mgt02 GeTe_HT_QZ]$ python3 make_table.py 
```

In the end, it will return a nice table as follows:
```
+------+-----------+---------------+---------------+----------------+--------+---------------+
|      | formula   | Space_group   |   E_formation |   E_above_hull |    Gap | Dir           |
|------+-----------+---------------+---------------+----------------+--------+---------------|
|    0 | SrTiO3    | P4mm          |  -3.56949     |    0           | 1.8884 | 1234-Sr1Ti1O3 |
|    1 | BaNbO3    | P4mm          |  -3.19402     |    0           | 0      | 262-Ba1Nb1O3  |
|    2 | TiPbO3    | P4mm          |  -2.74589     |    0           | 1.9236 | 1080-Ti1Pb1O3 |
|    3 | LiTcO3    | P4mm          |  -1.98956     |    0           | 0      | 890-Li1Tc1O3  |
|    4 | CsMoO3    | P4mm          |  -1.94924     |    0           | 0      | 547-Cs1Mo1O3  |
|    5 | RbAsO3    | P4mm          |  -1.69727     |    0           | 0      | 1405-Rb1As1O3 |
```

**Tip: one needs to be patient as there are thousands of data entries to be processed**

This command will automatically 
- read the structure and energy information from vasprun.xml file
- check the stability by calculation two quantities (E_formation and E_hull, **both are in eV/atom**). A stable structure should have E_hull = 0. The smaller the value is, the structure is more stable.

