I use the following procedure:

1. Use wigner.py by running `python /home/cavanes1/sharc/bin/wigner.py molden.freq -n 100`
2. Compile sharc-surfgen without the electric field. This step must be performed now if using energy bins. Otherwise, you can wait until step 5.
3. Make sure to `chmod +x sharc-surfgen.x`
4. Run geninp.py using `./geninp.sh`
5. If using an electric field, compile sharc-surfgen with the field enabled
6. Submit run.sh with `./submit.sl` or `python parallel.py` in order to run SHARC

geninp.py does the following:
1. Read initconds then move it out of directory
2. Write QM.in
3. Run sharc-surfgen.x with inQM.sh
4. Read QM.out
5. Write inputs to trajdata