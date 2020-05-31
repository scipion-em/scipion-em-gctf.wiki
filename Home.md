# What if Gctf binary does not work for me?

(1) check your GPUs
```
cat /proc/driver/nvidia/gpus/*/information
nvidia-smi
```

(2) read about the SM (streaming multiprocessor):
[https://en.wikipedia.org/wiki/CUDA#GPUs_supported](https://en.wikipedia.org/wiki/CUDA#GPUs_supported)

The Compute capability (CC version) in the table reflects the same number as SM in the binary name, e.g. *Gctf_v1.18_b2_sm60_cu9.0* is for GPU cards that support CC 6.0

(3) check your CUDA library:
```
ls /usr/local/cuda*
which nvcc
locate libcudart.so
```