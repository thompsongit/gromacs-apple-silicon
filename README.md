# GROMACS on Apple Silicon M4
Direct compilation of GROMACS with GPU acceleration is not straighforward for two reasons; 
1. Apple does not ship OpenMP support on its Slicon M architecture
2. Current GROMACS support for Apple Silicon GPUs is only via OpenCL (available but deprecated)

It is possible, however to compile/run GROMACS with GPU support on Apple Silicon. The instructions below have been tested on Apple MacBook M4 to provide one reliable pathway to get this working using the OpenMP libraries provided by Homebrew and the bundled OpenCL libraries on macOS.

## Pre-requisites
1. Install and/or update [Homebrew](https://brew.sh/)
2. Apple CLI Libs/tools (install via ```xcode-select --install```)

## Instructions
Install the required packages
```bash
brew install cmake fftw git libomp
```

##### Get the source
```bash
curl -O https://ftp.gromacs.org/gromacs/gromacs-2025.4.tar.gz
tar xvfz gromacs-2025.4.tar.gz
cd gromacs-2025.4
```

##### Build
```bash
mkdir build
cd build

cmake .. \
  -DGMX_GPU=OpenCL \
  -DGMX_OPENMP=ON \
  -DOpenMP_C_FLAGS="-Xpreprocessor -fopenmp -I/opt/homebrew/opt/libomp/include" \
  -DOpenMP_C_LIB_NAMES="omp" \
  -DOpenMP_CXX_FLAGS="-Xpreprocessor -fopenmp -I/opt/homebrew/opt/libomp/include" \
  -DOpenMP_CXX_LIB_NAMES="omp" \
  -DOpenMP_omp_LIBRARY="/opt/homebrew/opt/libomp/lib/libomp.dylib" \
  -DGMX_BUILD_OWN_FFTW=ON \
  -DREGRESSIONTEST_DOWNLOAD=ON \
  -DCMAKE_INSTALL_PREFIX=/opt/gromacs

  make -j$(sysctl -n hw.logicalcpu)
  make check
  sudo make install
```

##### Configure shell 
(Change ```.zshrc``` to ```.bash_profile``` if using bash)
```bash
echo 'source /opt/gromacs/bin/GMXRC' >> ~/.zshrc && source ~/.zshrc
```

##### Verify build
```bash
gmx mdrun -version
```
You should see something similar to the following confirming OpenCL and VkFFT support as stated in the [GROMACS docs](https://manual.gromacs.org/2025.4/install-guide/index.html#using-vkfft):
```
:-) GROMACS - gmx mdrun, 2025.4 (-:

Executable:   /opt/gromacs/bin/gmx
Data prefix:  /opt/gromacs
Working dir:  /Users/me/Downloads/gromacs-2025.4/build
Command line:
  gmx mdrun -version

GROMACS version:     2025.4
Precision:           mixed
Memory model:        64 bit
MPI library:         thread_mpi
OpenMP support:      enabled (GMX_OPENMP_MAX_THREADS = 128)
GPU support:         OpenCL
NBNxM GPU setup:     super-cluster 2x2x2 / cluster 8 (cluster-pair splitting on)
SIMD instructions:   ARM_NEON_ASIMD
CPU FFT library:     fftw-3.3.10
GPU FFT library:     VkFFT internal (1.3.1) with OpenCL backend
Multi-GPU FFT:       none
TNG support:         enabled
Hwloc support:       disabled
Tracing support:     disabled
C compiler:          /usr/bin/cc AppleClang 21.0.0.21000101
C compiler flags:    -Wno-missing-field-initializers -fno-stack-check -O3 -DNDEBUG
C++ compiler:        /usr/bin/c++ AppleClang 21.0.0.21000101
C++ compiler flags:  -Wno-reserved-identifier -Wno-missing-field-initializers -fno-stack-check -Weverything -Wno-c++98-compat -Wno-c++98-compat-pedantic -Wno-source-uses-openmp -Wno-c++17-extensions -Wno-documentation-unknown-command -Wno-covered-switch-default -Wno-switch-enum -Wno-switch-default -Wno-extra-semi-stmt -Wno-weak-vtables -Wno-shadow -Wno-padded -Wno-reserved-id-macro -Wno-double-promotion -Wno-exit-time-destructors -Wno-global-constructors -Wno-documentation -Wno-format-nonliteral -Wno-used-but-marked-unused -Wno-float-equal -Wno-conditional-uninitialized -Wno-conversion -Wno-disabled-macro-expansion -Wno-unused-macros -Wno-unsafe-buffer-usage -Wno-unused-parameter -Wno-unused-variable -Wno-newline-eof -Wno-old-style-cast -Wno-zero-as-null-pointer-constant -Wno-unused-but-set-variable -Wno-sign-compare -Wno-deprecated-declarations -Wno-cast-qual -Wno-cast-function-type-strict SHELL:-Xpreprocessor -fopenmp -I/opt/homebrew/opt/libomp/include -O3 -DNDEBUG
BLAS library:        External - detected on the system
LAPACK library:      External - detected on the system
OpenCL include dir:  /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/OpenCL.framework
OpenCL library:      /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/OpenCL.framework
OpenCL version:      1.2
```