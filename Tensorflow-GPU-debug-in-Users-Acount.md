# Bug 1
ImportError: No module named 'h5py'(working well in dlmachine)

check the install location of H5PY package, it should be install in /usr/local/lib/python3.5/dist-packages that all users can use it.

# BUg 2
ImportError: libcublas.so.9.0: cannot open shared object file: No such file or directory.

check the version of cuda and tensorflow(tensorflow1.6 should use cuda 9.0). Modify LD_LIBRARY_PATH (and CUDA_HOME) environment variable to point to cuda 8.0 directory (i.e. /usr/local/cuda-8.0).
 
[ImportError: libcublas.so.9.0](https://github.com/tensorflow/tensorflow/issues/15604)

[how to set LD_LIBRARY_PATH](https://askubuntu.com/questions/950313/set-ld-library-path-permanently-ubuntu);