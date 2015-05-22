# Introduction #
Tensor objects can be used to store and manipulate tensors of any rank.

# Using the Tensor class #
## Building Tensors ##

Tensors can be build using the `Tensor::build()` function.  For example,

    Tensor A = Tensor::build(kCore, "A", {1000, 1000});

builds an in-core tensor labeled "A" of rank 2 and dimensions (1000,1000).  The `build` function requires to specify the type of tensor.  The available options are

1 `kCore`, an in-core tensor
2 `kDisk`, a disk cachable tensor
3 `kDistributed`, a tensor suitable for parallel distributed computing

The last argument passed to the `Tensor::build()` function is a `std::vector<size_t>` vector with the dimensions of each tensor index.  For example,

    Tensor A = Tensor::build(kDisk, "A", {10, 20, 30, 40});

builds a four-dimensional tensor stored on disk.  Notice that all dimensions must be greater than zero.