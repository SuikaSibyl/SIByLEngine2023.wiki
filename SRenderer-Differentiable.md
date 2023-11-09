# Design Clarification

The current system design aims to implement a pure Vulkan differentiable rendering system.

### Gradient Resource Arrangement

All gradients are arranged in a huge `gradient buffer` resource. There are generally two reasons not to use separate buffers for different resources: 1) Vulkan can hardly support bindless buffers; 2) Slang can only do atomic add fp32 on RWByteAddressBuffer resource slot. 

The main performance concern here is the atomic addition will be too crowded and thus cause too much serialization. A solution provided here is to use multiple replications of a single gradient slot, therefore we can use hashing to amortize the simultaneous access. An even more appealing solution is to aggregate gradient over each warp/grid, but these resources are not accessible in raygen shader, therefore it is not so universal.

For advanced optimizers (e.g. momentum SGD, Adam), we also allocate an extra huge `auxiliary buffer` for additional information (momentum, squared gradients, etc.).