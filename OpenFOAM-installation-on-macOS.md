# OpenFOAM installation instructions for macOS
Prepared by Ivan Batistić and Philip Cardiff

***

## Preliminaries

- Install Xcode and the Xcode command line tools
 ```
xcode-select --install
```
- Install Homebrew. There are many guides for this (such as [this one](https://mac.install.guide/homebrew/3)), and the process is simple.

- Use Homebrew to install the required packages:
```
brew install open-mpi
brew install boost
brew install cgal
brew install metis
brew install libomp
brew install scotch
```
- Download and install ParaView from the [website](https://www.paraview.org/download/).
Add an alias to launch it from a terminal within an OpenFOAM case:
```
echo "alias parax="touch case.foam && open -n case.foam &"" >> $HOME/.bash_profile
```
- To avoid terminal warnings during OpenFOAM compilation, add the following to `.bash_profile` to raise the file descriptor limit:
```
echo "[ "$(ulimit -n)" -lt "4096" ] && ulimit -n 4096" >> $HOME/.bash_profile
```

- Install GNU sed (`gsed`) and make it the default `sed`:
```
brew install gsed
echo "PATH="/opt/homebrew/opt/gnu-sed/libexec/gnubin:$PATH"" >> $HOME/.bash_profile
```

***


### Making case-sensitive volume for OpenFOAM installation 

A Case sensitive volume for OpenFOAM installations can be constructed using `diskutil`. 
```
diskutil ap addVolume disk3 'Case-sensitive APFS' OpenFOAM -role D
```
This approach is based on a post by Kevin Nolan on [CFDonline](https://www.cfd-online.com/Forums/openfoam-installation/253538-installing-openfoam-macos-apple-silicon-2.html#post879486).

***

## OpenFOAM 12 on macOS 15.4.1 (24E263, m4 Pro chip)

Locate terminal in `/Volumes/OpenFOAM/` and clone OpenFOAM-12 repository:   
```
cd /Volumes/OpenFOAM/
git clone https://github.com/OpenFOAM/OpenFOAM-12.git
cd OpenFOAM-12
```  
Instruction on making case-sensitive volume called OpenFOAM can be found in the first section.

Download the OpenFOAM-12 patch for macOS system (from [openfoam-os-x](https://github.com/mrklein/openfoam-os-x/tree/master#) repository), patch can be downloaded using:  
```
curl -O https://github.com/mrklein/openfoam-os-x/master/OpenFOAM-12-17d0158143.patch
```
Check out the commit corresponding to the patch:  
```
git checkout 17d0158143
```  
Apply patch:  
```
git apply OpenFOAM-12-17d0158143.patch
```  
or, if this fails, then
```
git apply --reject --whitespace=fix OpenFOAM-12-17d0158143.patch
```

In the file `wmake/rules/darwin64Clang/c`, replace: `xcrun cc -arch x86_64` with `xcrun cc -arch arm64`.  
Same in `wmake/rules/darwin64Clang/c++` file replace: `xcrun c++ -arch x86_64 -std=c++14` with `xcrun c++ -arch arm64 -std=c++14`

Check the installed scotch version using `brew info scotch` and update the `SCOTCH_VERSION` and `SCOTCH_ARCH_PATH` in `etc/congif.sh/scotch`:
```
export SCOTCH_VERSION=scotch-system
export SCOTCH_ARCH_PATH=/opt/homebrew/Cellar/scotch/7.0.7
```

In `etc/bashrc` set the following decomposition library options:
```
export SCOTCH_TYPE=system
export METIS_TYPE=none
export PARMETIS_TYPE=none
export ZOLTAN_TYPE=none
```
Download the patch for the `etc` directory: [etc.OpenFOAM-12.patch](https://github.com/user-attachments/files/20137704/etc.OpenFOAM-12.patch)      
Apply patch:  
```
git apply etc.OpenFOAM-12.patch
```   


The use of the `template` keyword causes compilation errors in the following code snippet:
```
FvFaceCellWave<FvWallInfoType, TrackingData>::template
listListSizes(mesh.boundary()),
```
and should look like this:
```
FvFaceCellWave<FvWallInfoType, TrackingData>::listListSizes(mesh.boundary()),
```
The template keyword should be removed in the following files::  
- `fvPatchDistWaveTemplates.C` on lines 118:  
File path: `./src/finiteVolume/fvMesh/wallDist/fvPatchDistWave/fvPatchDistWaveTemplates.C`
- `fvcSmooth.C` on lines 102, 207 and 315:  
File path: `finiteVolume/fvc/fvcSmooth/fvcSmooth.C`
- `fvMeshStitchersMoving.C` on lines 594 and 644:  
File path: `./src/fvMeshStitchers/moving/fvMeshStitchersMoving.C`
- `smoothDelta.C` on line 119:  
File path: `./src/MomentumTransportModels/momentumTransportModels/LES/LESdeltas/smoothDelta/smoothDelta.C`

In `./src/OSspecific/POSIX/signals/sigFpe.C` comment out line in which `xmmintrin.h` is included:
```
#if defined(darwin64)
//#include <xmmintrin.h>
#include <sys/mman.h>
#include <unistd.h>
#endif
```
In the same file, replace the following code:
```
        #if defined(darwin64)
	 _mm_setcsr(_MM_MASK_MASK &~
	            (_MM_MASK_OVERFLOW|_MM_MASK_INVALID|_MM_MASK_DIV_ZERO));
        #endif
```
with
```
	#if defined(__x86_64__) || defined(_M_X64)
            #include <xmmintrin.h> // needed for _mm_setcsr and masks

            _mm_setcsr(_MM_MASK_MASK &~
	       (_MM_MASK_OVERFLOW | _MM_MASK_INVALID | _MM_MASK_DIV_ZERO));
        #endif
```

After applying all changes, compile OpenFOAM using:
```
source etc/bashrc
./Allwmake -j -s -k | tee log.Allwmake
```
Add alias to `.bash_profile`
```
echo "alias openfoam12='source /Volumes/OpenFOAM/OpenFOAM-12/etc/bashrc'" >> $HOME/.bash_profile
```

***


## OpenFOAM 9 on macOS 15.4.1 (24E263, m4 Pro chip)

Locate terminal in `/Volumes/OpenFOAM/` and clone OpenFOAM-9 repository:   
```
cd /Volumes/OpenFOAM/
git clone https://github.com/OpenFOAM/OpenFOAM-9.git
cd OpenFOAM-9
```  
Instruction on making case-sensitive volume called OpenFOAM can be found in the first section.

Download the OpenFOAM-9 patch for macOS system (from [openfoam-os-x](https://github.com/mrklein/openfoam-os-x/tree/master#) repository), patch can be downloaded using:  
```
curl -O https://github.com/mrklein/openfoam-os-x/master/OpenFOAM-9-2b1d7d67c.patch
```
Check out the commit corresponding to the patch:  
```
git checkout 2b1d7d67c
```  
Apply patch:  
```
git apply OpenFOAM-9-2b1d7d67c.patch
```  

In the file `wmake/rules/darwin64Clang/c`, replace: `xcrun cc -arch x86_64` with `xcrun cc -arch arm64`.  
Same in `wmake/rules/darwin64Clang/c++` file, replace: `xcrun c++ -arch x86_64 -std=c++14` with `xcrun c++ -arch arm64 -std=c++14`

Check the installed scotch version using `brew info scotch` and update the `SCOTCH_VERSION` and `SCOTCH_ARCH_PATH` in `etc/congif.sh/scotch`:
```
export SCOTCH_VERSION=scotch-system
export SCOTCH_ARCH_PATH=/opt/homebrew/Cellar/scotch/7.0.7
```

In `./src/OSspecific/POSIX/signals/sigFpe.C` comment out line in which `xmmintrin.h` is included:
```
#if defined(darwin64)
//#include <xmmintrin.h>
#include <sys/mman.h>
#include <unistd.h>
#endif
```
In the same file, comment the code on lines 214-219:
```
        #if defined(darwin64)
        //_mm_setcsr(_MM_MASK_MASK &~
        //           (_MM_MASK_OVERFLOW|_MM_MASK_INVALID|_MM_MASK_DIV_ZERO));
        #endif
```
In `/src/OpenFOAM/containers/Lists/FixedList/FixedList.C` replace line 90 with:
```
    if (this->size() < a.size())
```

After applying all changes, compile OpenFOAM using:
```
source etc/bashrc
./Allwmake -j -s -k | tee log.Allwmake
```

During compilation, many warnings appear due to the use of the move function without the `std::` namespace.  
This can be resolved by adding `using std::move`; in each source file, but in the end, it’s only a warning.

Add alias to `.bash_profile`
```
echo "alias openfoam9='source /Volumes/OpenFOAM/OpenFOAM-9/etc/bashrc'" >> $HOME/.bash_profile
```

***


## OpenFOAM-v2412 on macOS 15.4.1 (24E263, m4 Pro chip)

Installation steps here are the same posted by Kevin Nolan on [CFDonline](https://www.cfd-online.com/Forums/openfoam-installation/253538-installing-openfoam-macos-apple-silicon-2.html#post879486).

Locate terminal in `/Volumes/OpenFOAM/` and download OpenFOAM-v2412:   
```
cd /Volumes/OpenFOAM/
curl -L https://dl.openfoam.com/source/v2412/OpenFOAM-v2412.tgz > OpenFOAM-v2412.tgz 
tar xzf OpenFOAM-v2412.tgz
cd OpenFOAM-v2412
```  
Instructions for creating a case-sensitive volume named OpenFOAM can be found in the first section.

Check the installed scotch version using 
```brew info scotch```
 and update the `SCOTCH_VERSION` and `SCOTCH_ARCH_PATH` in `etc/congif.sh/scotch`:
```
export SCOTCH_VERSION=scotch-system
export SCOTCH_ARCH_PATH=/opt/homebrew/Cellar/scotch/7.0.7
```
Override default settings in the OpenFOAM build system, without editing the global files:
```
mkdir -p $HOME/.OpenFOAM
echo 'WM_COMPILER=Clang' > $HOME/.OpenFOAM/prefs.sh
echo 'WM_COMPILE_OPTION=Opt' >> $HOME/.OpenFOAM/prefs.sh
echo 'WM_MPLIB=SYSTEMOPENMPI' >> $HOME/.OpenFOAM/prefs.sh
echo 'export WM_NCOMPPROCS=$(sysctl -n hw.ncpu)' >> $HOME/.OpenFOAM/prefs.sh
echo 'WM_LABEL_SIZE=32' >> $HOME/.OpenFOAM/prefs.sh
```

After applying all changes, compile OpenFOAM:
```
source etc/bashrc
./Allwmake -j -s -k | tee log.Allwmake
```
Add an alias to your `.bash_profile`
```
echo "alias openfoamv2412='source /Volumes/OpenFOAM/OpenFOAM-v2412/etc/bashrc'" >> $HOME/.bash_profile
```
If you use a `run` folder, create it:
```
mkdir -p /Volumes/OpenFOAM/$USER-$WM_PROJECT_VERSION
mkdir -p /Volumes/OpenFOAM/$USER-$WM_PROJECT_VERSION/run
```
Then update the path in `/Volumes/OpenFOAM/OpenFOAM-v2412/etc/bashrc`
```
export WM_PROJECT_USER_DIR="/Volumes/OpenFOAM/${USER:-user}-$WM_PROJECT_VERSION"
```
***

## OpenFOAM-v2406 on macOS 15.4.1 (24E263, m4 Pro chip)

Follow the same steps as for v2412.

***

## OpenFOAM-v2312 on macOS 15.4.1 (24E263, m4 Pro chip)

Follow the same steps as for v2412, with one change:

Edit the file `./src/OpenFOAM/db/IOstreams/memory/memoryStreamBuffer.H` at lines 523 and 524 to:
```
// Increase capacity (doubling)
 newCapacity =
     Foam::max(label(len), label(2*storage_.size()));
```


***

## Installing PETSc from source on macOS 15.4.1 (24E263, m4 Pro chip)

These steps describe how to build PETSc from source on macOS.
In this example, the installation directory is a case-sensitive OpenFOAM volume.

```
cd /Volumes/OpenFOAM
git clone -b main https://gitlab.com/petsc/petsc.git
cd petsc
```
Configure the build:

```
./configure --with-mpi=1 --with-debugging=0 COPTFLAGS='-O3 -march=native -mtune=native' CXXOPTFLAGS='-O3 -march=native -mtune=native' FOPTFLAGS='-O3' --with-mumps=1 --download-mumps=yes --with-hypre=1 --download-hypre=yes --download-scalapack
```

> [!NOTE]  
> This configuration is optimized for performance and includes MUMPS, HYPRE, and ScaLAPACK.

> [!NOTE]  
> PETSc defaults to using 32-bit integers for indexing (`sizeof(PetscInt) == 4`).
> For larger index sizes, or to ensure compatibility with an OpenFOAM build that
> uses 64-bit `label`s, PETSc can be configured to use 64-bit indices by passing
> [`--with-64-bit-indices`](https://petsc.org/main/manualpages/Sys/PetscInt/)
> to the `configure` script.

Compile the code:

```
make -j PETSC_DIR=/Volumes/OpenFOAM/petsc PETSC_ARCH=arch-darwin-c-opt all 
```

Set environment variables by adding `PETSC_DIR` and `PETSC_ARCH` to `./bash_profile`:

```
echo "export PETSC_DIR=/Volumes/OpenFOAM/petsc" >> $HOME/.bash_profile
echo "export PETSC_ARCH=arch-darwin-c-opt" >> $HOME/.bash_profile
```

You are now ready to build solids4foam with PETSc support. 
Don't forget to your profile or restart your terminal:

