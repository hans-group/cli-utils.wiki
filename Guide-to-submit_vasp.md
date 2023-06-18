## Features

- Creates SLURM job script and submit
- Can only create job script and don't submit
- Checks the missing files (`POSCAR`, `POTCAR`, `KPOINTS`, and `INCAR`) before submission

## Usage

```console
user@server:~$ submit_vasp --help
Usage: submit_vasp [OPTIONS]

Options:
  -d, --calc-dir <CALC_DIR>
          Calculation directory [default: .]
  -J, --job-name <JOB_NAME>
          Job name
  -p, --partition <PARTITION>
          Partition name [default: g1]
  -N, --num-nodes <NUM_NODES>
          Number of nodes [default: 1]
  -n, --num-tasks-per-node <NUM_TASKS_PER_NODE>
          Number of tasks per node [default: 16]
  -w, --nodelist <NODELIST>
          Name of node. Optional
      --exclude <EXCLUDE>
          List of nodes to exclude
      --vasp-bin <VASP_BIN>
          VASP binary name. Default is 6.3.2/std [default: 6.3.2/std]
      --dry
          Do not submit job
  -h, --help
          Print help
```

## Configuring `vasp_bins.json`

You have to create `vasp_bins.json` in the directory `~/.config`. The file should look like:

```json
{
  "6.3.2/std": "/path/to/the/vasp/executable/binary"
}
```
In each row, the `key` is the name of binary (used for the option `--vasp-bin`)
The rule is  `"[version]/[suffix]"`. `suffix` includes `std`,`gam`,`ncl`, `std_vaspsol`, ...

> For group members: contact Minjoon Hong for example file


## Example usage

```console
user@server:~$ submit_vasp -J asd -p g3 -N 4 -n 24 --nodelist n087,n088,n089,n090
```
