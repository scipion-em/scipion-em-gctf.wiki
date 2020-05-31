# What if Gctf binary does not work for me?

(1) check your GPUs
```
cat /proc/driver/nvidia/gpus/*/information
nvidia-smi
```

(2) know about the  SM (streaming multiprocessor):
[https://en.wikipedia.org/wiki/CUDA#GPUs_supported](https://en.wikipedia.org/wiki/CUDA#GPUs_supported)

The Compute capability (version) in the table reflects the same number as SM

(3) check your cuda library:
```
ls /usr/local/
which nvcc
locate libcudart.so
```