# OpenFOAM installation instructions for macOS
Prepared by Ivan Batistić and Philip Cardiff

## Making case-sensitive volume for OpenFOAM installation 

Case sensitive volume for OpenFOAM installations can be constructed using `diskutil`. 
```
diskutil ap addVolume disk3 'Case-sensitive APFS' OpenFOAM -role D
```
This approach is taken from Kevin Nolan CFDonline [post](https://www.cfd-online.com/Forums/openfoam-installation/253538-installing-openfoam-macos-apple-silicon-2.html#post879486).

## OpenFOAM 12 on macOS 15.4.1 (24E263, m4 Pro chip)

Locate terminal in `/Volumes/OpenFOAM/` and clone OpenFOAM-12 repository:   
```
cd /Volumes/OpenFOAM/
git clone https://github.com/OpenFOAM/OpenFOAM-12.git
```  
Instruction on making case-sensitive volume called OpenFOAM can be found in the first section.

Download OpenFOAM-12 patch for macOS system (from [openfoam-os-x](https://github.com/mrklein/openfoam-os-x/tree/master#) repository), patch can be downloaded using:  
`curl -O https://github.com/mrklein/openfoam-os-x/master/OpenFOAM-12-17d0158143.patch`
Checkout to the patch number hash number:  
`git checkout 17d0158143`  
Apply patch:  
`git apply OpenFOAM-12-17d0158143.patch`  

In `wmake/rules/darwin64Clang/c` file replace: `xcrun cc -arch x86_64` with `xcrun cc -arch arm64`.  
Same in `wmake/rules/darwin64Clang/c++` file replace: `xcrun c++ -arch x86_64 -std=c++14` with `xcrun c++ -arch arm64 -std=c++14`

Check scotch version using `brew info scotch` and update the `SCOTCH_VERSION` and `SCOTCH_ARCH_PATH` in `etc/congif.sh/scotch`:
```
export SCOTCH_VERSION=scotch-system
export SCOTCH_ARCH_PATH=/opt/homebrew/Cellar/scotch/7.0.7
```

In `etc/bashrc` set following decomposition libraries:
```
export SCOTCH_TYPE=system
export METIS_TYPE=none
export PARMETIS_TYPE=none
export ZOLTAN_TYPE=none
```
Download patch for `etc` directory:  
[etc.OpenFOAM-12.patch](https://github.com/user-attachments/files/20137704/etc.OpenFOAM-12.patch)   
Apply patch:  
`git apply etc.OpenFOAM-12.patch`   




`template` keyword is making problem for compiler in the code like this:  
```
FvFaceCellWave<FvWallInfoType, TrackingData>::template
listListSizes(mesh.boundary()),
```
and should look like this:
```
FvFaceCellWave<FvWallInfoType, TrackingData>::listListSizes(mesh.boundary()),
```
The keyword template needs to be removed in following files:  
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
In same file replace code:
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

The code is now ready for compilation:
```
source etc/bashrc
./Allwmake -j -s -k | tee log.Allwmake
```