Welcome to the Wiki. There are compilation instructions here. They're how I compile the code (which may not be the correct method but they get there.)

Go to the culib8 folder and run:

`gfortran -c *.FOR`

Then go back to the DWUCK4 folder. You should the run:

`gfortran -c DWxxx.FOR` choosing the correct DWxxx file for your operating system (so most likely UNIX if you're on Linux).

Then one should run:

`gfortran *.o culib8/*.o DWUCK4.FOR -o DWUCK4.exe`

or word to that effect that make the DWUCK4.exe executable.

Now you should run:

`/path/to/dwuck4/DWUCK4.exe < input_file.in`

to run the calculations.
