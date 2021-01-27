# 1. Background

## 1.1 GPU Offloading in LLVM
In LLVM, the binary code on targets is combined with the host code together to perform GPU offloading. All the supported target devices are specified while building LLVM, such as NVIDIA/AMD GPU. The devices are indexed from 0.
To store the target binary code, LLVM uses a struct `__tgt_bin_desc`, which is declared as follows.

```c
struct __tgt_bin_desc{
uint32_t NumDevices;
 __tgt_device_image *DeviceImages;
 __tgt_offload_entry *EntriesBegin;
 __tgt_offload_entry *EntriesEnd;
};
```

`NumDevices` is the total number of supported devices. `*DeviceImages` is a pointer to the array of device images, which contains the target binary code.
`*EntriesBegin` and `*EntriesEnd` are to specify where the offloaded functions are located. The ending address is not inclusive, which means that it points to the byte right after the target binary code and will not be accessed.

Each device image corresponds one target device. For instance, image 0 could be for NVIDIA GPU and image 1 could be for AMD GPU. They are different images but belong to the same `__tgt_bin_desc` struct.
The device image uses its own starting and ending address to specify the location of its binary code, but shares the same entry addresses with `__tgt_bin_desc`.

```c
struct __tgt_device_image{
 void *ImageStart;
 void *ImageEnd;
 __tgt_offload_entry *EntriesBegin;
 __tgt_offload_entry *EntriesEnd;
};
```

For example, given a binary code for NVIDIA GPU with size of 2048 bytes and a starting address of the image `p`, the ending address for this image would be `p + 2048`. The binary code is loaded to this memory chunk in-between.
Similarly, there could be another device image for AMD GPU. Please notice that LLVM allows to create multiple images for different NVIDIA GPUs, such as device image 0 for NVIDIA Tesla V100 and device image 1 for NVIDIA Tesla P100.
LLVM assumes the images are stored in the same order as supported devices. For instance, the very first image is for device 0 and the second one is for device 1.