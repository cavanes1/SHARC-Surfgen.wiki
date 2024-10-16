I use the following procedure:

1. Use wigner.py by running `python $SHARC/wigner.py sharc-main/molden.freq -n 100`
2. Compile sharc-surfgen without the electric field. This step must be performed now if using energy bins. Otherwise, you can wait until step 5.
3. Make sure to `chmod +x sharc-surfgen/surfgen.x sharc-surfgen/dip.x sharc-surfgen/qm.x sharc-main/run.sh sharc-main/QM/runQM.sh sharc-main/QM/inQM.sh`
4. Run geninp.py using `./geninp.sh`
5. If using an electric field, compile sharc-surfgen with the field enabled
6. Submit run.sh with `./submit.sl` or `python parallel.py` in order to run SHARC

geninp.py does the following:
1. Read initconds then move it out of directory
2. Write QM.in
3. Run sharc-surfgen.x with inQM.sh
4. Read QM.out
5. Write inputs to trajdata