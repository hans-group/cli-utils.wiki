Welcome to the cli-utils wiki!

## Usages

### `gotojob`

```console
user@server:~$ gotojob
gotojob
gotojob v0.1.0 by Minjoon Hong
change current directory to working directory of a slurm job
usage: gotojob [SLURM_JOBID]
```

Example:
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

Example:
```console
user@server:~$ animate_vibmode_orca -s 1.0 -n 10  # Use 10 points for aniamation, where norm of displacement is 1.0
```

### `submit_orca`

```console
user@server:~$ submit_orca --help
Usage: submit_orca [OPTIONS]

Options:
  -d, --calc-dir <CALC_DIR>                      [default: .]
  -J, --job-name <JOB_NAME>                      Job name
  -p, --partition <PARTITION>                    Partition name [default: g4]
  -n, --num-tasks-per-node <NUM_TASKS_PER_NODE>  Number of tasks per node [default: 32]
      --node <NODE>                              Name of node. Optional
  -r, --remove-tdir                              Remove temporary directory
      --dry                                      Do not submit job
  -h, --help
```

Example:
```console
user@server:~$ submit_orca -d myjob -J optimize_mol -p g4 -n 16 --node n094 -r
```

### `submit_vasp`

See separate guide [here](https://github.com/hans-group/cli-utils/wiki/Guide-to-submit_vasp).

### `vasp_mdstat`

Just run command `vasp_mdstat`, and it will produce `T.png`, `PE.png`, `KE.png`, `Etot.png`, and `data.txt`.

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

Example:
```console
user@server:~$ kpointsgen -g G -n 7 7 1  # 7 x 7 x 1 Gamma-centered grid
user@server:~$ kpointsgen -g G -d 4.0    # Gamma-centerd grid with density = 4.0 Å
user@server:~$ kpointsgen -g G -n 7 7 1 -d 4.0    # ERROR! -n and -d cannot be used simultaneously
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

Before using, the user should set environment variable `POTCAR_PATH_PREFIX` in the file `~/.bashrc` or `~/.zshrc` or etc.
For example, in `.bashrc`:
```bash
export POTCAR_PATH_PREFIX=$HOME/POTCAR  # May differ
```
In the directory `POTCAR_PATH_PREFIX`, there should be subdirectories that contains POTCAR file for each element. ex)`Cu`, `O`, ...

Example:
```console
user@server:~$ pos2pot  # Automatic mode
user@server:~$ pos2pot -p myfile.vasp  # custom path for POSCAR file
user@server:~$ pos2pot -m  # prompts user to select PAW POTCARs
user@server:~$ pos2pot -m -p Pt=Pt,O=O # specify the POTCARs to select in command-line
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

### `vasp_set`
```console
user@server:~$ vasp_set --help
Usage: vasp_set [OPTIONS]

  Setting up input files for VASP calculation.

Options:
  -d, --directory TEXT      calculation directory
  -s, --vasp_settings TEXT  vasp parameters settings TOML file
  --help                    Show this message and exit.
```
Example: `input_params.toml`
```
[incar]
algo = "Fast"
ediff = 1e-5
ediffg = -0.02
encut = 520
gga = "RP"
ibrion = 2
isif = 3
ismear = 0
ispin = 2
isym = 0
ivdw = 11
kpar = 4
laechg = false
lcharg = false
lreal = false
lwave = false
ncore = 4
nelm = 120
nsw = 300
prec = "Normal"
sigma = 0.05

[kpoints]
mesh = [11, 11, 11]
method = "gamma"

[potcar]
Co = "Co"
H = "H"
Mn = "Mn_pv"
O = "O"

[incar.magmom]
Co = 2
H = 0
Mn = 2
O = 0

[incar.ldauj]
Co = 0
H = 0
Mn = 0
O = 0

[incar.ldauu]
Co = 3.32
H = 0
Mn = 3.9
O = 0

[incar.ldaul]
Co = 2
H = -1
Mn = 2
O = -1

```
