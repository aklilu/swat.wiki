* Building SWAT from this repository

** Prerequisites

By default gfortran from GCC is used. Other Fortran compiler can be
used by supplying a corresponding name to
~-DCMAKE_Fortran_COMPILER=<name>~ like ~ifort~ provided it is
properly installed. You may consider using ~cmake-gui~ in place of ~cmake~ if you don't feel comfortable with a command line.

*** Windows

- [[http://www.mingw.org/wiki/Getting_Started][MinGW with gfortran and MSYS]]
- [[http://www.cmake.org/][CMake build system]]
- [[http://msysgit.github.com/][msysGit]] (and optionally [[http://code.google.com/p/tortoisegit/][TortoiseGit]]) is recommended but no necessary as
  current version can be downloaded as a [[https://github.com/mlt/swat/archive/master.zip][ZIP file]]

*** Ubuntu GNU/Linux

#+BEGIN_SRC sh :eval no
sudo apt-get install git gfortran cmake make
#+END_SRC

** GCC

The following is for MS Windows. Instructions for Ubuntu GNU/Linux are
similar just skip generator part (~-G "MSYS Makefiles~").

#+BEGIN_SRC sh :eval no
git clone https://github.com/mlt/swat.git
cd swat
mkdir -p build/Debug build/Release
cd build/Debug
cmake -DCMAKE_Fortran_FLAGS=-Og -DCMAKE_BUILD_TYPE=Debug -G "MSYS Makefiles" ../..
make -j 4
cd ../Release
cmake "-DCMAKE_Fortran_FLAGS_RELEASE=-march=native -Ofast" -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXE_LINKER_FLAGS=-s -G "MSYS Makefiles" ../..
make -j 4
make package
#+END_SRC

*Hint:* You may want to [[http://support.microsoft.com/kb/282301][enable /Quick Edit/]] for the ease of
copy-pasting in a command window if on Windows. [[http://stackoverflow.com/questions/131955/keyboard-shortcut-to-paste-clipboard-content-into-command-prompt-window-win-xp][Also this link]]

*** Useful flags with GCC
**** Debugging
#+BEGIN_EXAMPLE
-ggdb -fimplicit-none -Wall -Wextra -Wtabs -ffpe-trap=invalid -finit-real=snan -Wuninitialized -Wno-unused -freal-4-real-8
#+END_EXAMPLE

**** Release
#+BEGIN_EXAMPLE
-Ofast -fimplicit-none -Wall -Wextra -Wtabs -Wuninitialized -Wno-unused -freal-4-real-8
#+END_EXAMPLE

*** Profile guided optimization

2-pass compilation may help to gain some performance by optimizing
CPU instructions for most likely conditional branching in the code.

Note that gfortran generated code is slower than that of Intel. Even
with PGO resulting speed won't be stunning though you'll notice some
difference.

For PGO build to work, copy an existing ~TxtInOut~ folder into a
cloned repository ~swat~ and do the following starting from repository
root

#+BEGIN_SRC sh :eval no
mkdir -p build/PGO
cd build/PGO
cmake "-DCMAKE_Fortran_FLAGS=-march=native -Ofast" -DCMAKE_BUILD_TYPE=PGO -DCMAKE_EXE_LINKER_FLAGS=-s -G "MSYS Makefiles" ../..
make -j 4
#+END_SRC

After first pass, SWAT will run your model and run statistics will be
collected to adjust conditional branching code for the second
pass. Final executable is in ~src~ sub-folder.

** LLVM via DragonEgg

It is possible to use [[http://llvm.org/][LLVM]] optimizers and code generator by means of [[http://dragonegg.llvm.org/][DragonEgg]] project, a GCC plugin.

#+BEGIN_SRC sh :eval no
mkdir -p build/LLVM
cd build/LLVM
cmake "-DCMAKE_Fortran_FLAGS=-fplugin=dragonegg -fplugin-arg-dragonegg-enable-gcc-optzns -O4" -DCMAKE_EXE_LINKER_FLAGS=-s -G "MSYS Makefiles" ../..
make -j 4
#+END_SRC

** Intel Fortran

Something like the following should do the job for Intel Fortran
compiler once you change directory to cloned git repository.

#+BEGIN_SRC sh :eval no
mkdir -p build/ifort
cd build/ifort
cmake -DCMAKE_Fortran_COMPILER=ifort -DCMAKE_Fortran_FLAGS_RELEASE=-fast -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXE_LINKER_FLAGS=-s ../..
make -j 4
#+END_SRC

*** Useful flags with ifort
**** Debugging
#+BEGIN_EXAMPLE
-gdwarf-3 -check all,nopointers -fp-stack-check -fstack-protector-all -ftrapuv -opt-multi-version-aggressive -warn all -warn notruncated_source -warn nounused -diag-disable 8291 -diag-disable 8290 -diag-disable 5415
#+END_EXAMPLE

**** Release
#+BEGIN_EXAMPLE
-fast -fp-model fast=2 -opt-multi-version-aggressive -warn all -warn notruncated_source -warn nounused -diag-disable 8291 -diag-disable 8290 -diag-disable 5415
#+END_EXAMPLE

*** PGO

#+BEGIN_SRC sh :eval no
mkdir -p build/IPGO
cd build/IPGO
cmake -DCMAKE_Fortran_COMPILER=ifort -DCMAKE_Fortran_FLAGS=-fast -DCMAKE_BUILD_TYPE=IPGO -DCMAKE_EXE_LINKER_FLAGS=-s ../..
make -j 4
#+END_SRC

