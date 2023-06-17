Welcome to the cli-utils wiki!

## Usages

### `gotojob`

```console
user@server:~$ gotojob 100000 # go to submission directory of job 100000
```

### `animate_vibmode_orca`

```
user@server:~$ animate_vibmode_orca --help
Usage: animate_vibmode_orca [OPTIONS]

  Animate a vibrational mode from ORCA calculation.

Options:
  -s, --scale FLOAT         Scale factor for displacements.
  -n, --num_points INTEGER  Number of points in the mesh.
  --xyz_file TEXT           XYZ file to read.
  --hess_file TEXT          Hessian file to read.
  --help                    Show this message and exit.
```

### `submit_orca`

TODO

### `vasp_mdstat`

TODO

### `check_ef_vasp`

```console
user@server:~$ check_ef_vasp --help
Check convergence of vasp geometry optimization

Usage: check_ef_vasp [OPTIONS]

Options:
  -d, --dir <DIR>      The directory where the calculation is performed [default: .]
  -f, --no-force       If turned on, forces are not checked
  -w, --write-results  If turned on, results are written to "convergence.dat"
  -h, --help           Print help
  -V, --version        Print version
```

### `kpointsgen`

```console
user@server:~$ kpointsgen help
Generates KPOINTS file for VASP calculations

Usage: kpointsgen [OPTIONS]

Options:
  -g, --grid-scheme <GRID_SCHEME>
          The scheme to generate the k-points grid. Defaults to Gamma, which means the program will generate a Gamma-centered grid. Available options are: - Gamma (or G, g): Gamma-centered grid - Monkhorst (or M, m): Monkhorst-Pack grid [default: Gamma]
  -n, --ngrids <NGRIDS> <NGRIDS> <NGRIDS>
          The number of k-points along each direction. Defaults to 1 1 1, which means the program will generate a single k-point
  -d, --density <DENSITY>
          The density of k-points along each direction. Requires POSCAR file
  -h, --help
          Print help
  -V, --version
          Print version
```

### `pos2pot`

```console
user@server:~$ pos2pot --help
Generates POTCAR from POSCAR. Generated POTCAR will be written to the same directory as POSCAR. If the POTCAR file already exists, it will be overwritten

Usage: pos2pot [OPTIONS]

Options:
  -p, --poscar-path <POSCAR_PATH>  The path to the POSCAR file. Defaults to "POSCAR" [default: POSCAR]
  -m, --manual                     Manual mode or not. If manual mode is enabled, the user has to provide POTCARs to use, or will be prompted to select the POTCARs. Defaults to false, which means the program will automatically select the recommended POTCARs
  -p, --potcars <POTCARS>          The elements and corresponding POTCARs to be used. If not given, the program will prompt the user to select the POTCARs. Only used when manual mode is enabled
  -h, --help                       Print help
  -V, --version                    Print version
```


### `ndstat`

No description needed :)

### `qst`

```console
user@server:~$ qst --help
Print status of jobs on the HPC cluster

Usage: qst [OPTIONS]

Options:
  -u, --user <USER>            The user whose jobs to be printed. Defaults to the current user
  -n, --num-print <NUM_PRINT>  Number of jobs to be printed. Defaults to all jobs
  -h, --help                   Print help
  -V, --version                Print version
```

### `symmetrize_poscar`

```console
user@server:~$ symmetrize_poscar --help
Symmetrize POSCAR file

Usage: symmetrize_poscar [OPTIONS] --input <INPUT>

Options:
  -i, --input <INPUT>      Input POSCAR file
  -s, --symprec <SYMPREC>  Tolernace for symmetry detection [default: 1e-6]
  -h, --help               Print help
  -V, --version            Print version
```

