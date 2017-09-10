# Random notes

Getting clang to emit bytecode for gbwt.cpp

```
clang -c -emit-llvm -o gbwt.bc -D_GLIBCXX_PARALLEL -fopenmp=libomp -I/usr/lib/gcc/x86_64-redhat-linux/7/include/ -std=c++11 -I/home/jbollema/include gbwt.cpp
```