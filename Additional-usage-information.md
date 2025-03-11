## What geninp.py does
1. Read initconds then move it out of directory
2. Write QM.in
3. Run sharc-surfgen.x with inQM.sh
4. Read QM.out
5. Write inputs to trajdata

## Tools in the trajdata directory
The main analysis toolset for examining product branching ratio is called using collectgeominfo.sh, which runs analyzegeom.py. Then, readcollect.py can be used to reanalyze the generated output.txt file.

Additionally, there are:
* edist.py: Prints a list of initial total trajectory energies and optionally generates a histogram. Can be submitted to SLURM using submit.sl.
* datarip.py: Analyzes trajectory energies and writes an output file (data.txt) that is designed for generating an electronic state population vs time plot.
* xyzripper.py: Generates .xyz geometry files for the time steps of a trajectory.