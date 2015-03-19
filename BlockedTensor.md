# Introduction #
A BlockedTensor object stores a collection of tensors that represent blocks of a larger tensor.  In addition, the BlockedTensor class extends the capabilities of the Tensor class by adding semantic information about the tensor indices.  

# Using the BlockedTensor class #
## Defining orbital spaces ##

Orbital spaces can be created with the class static functions `BlockedTensor::add_mo_space` and `BlockedTensor::add_composite_mo_space`.  For example, the following code defines the space of alpha occupied ("o") and virtual ("v") orbitals:

    BlockedTensor::add_mo_space("o","i,j,k,l",{0,1,2,3,4},AlphaSpin);
    BlockedTensor::add_mo_space("v","a,b,c,d",{5,6,7,8,9},AlphaSpin);
    BlockedTensor::add_mo_space("O","I,J,K,L",{0,1,2,3,4},BetaSpin);
    BlockedTensor::add_mo_space("V","A,B,C,D",{5,6,7,8,9},BetaSpin);

`BlockedTensor::add_mo_space` require a list of indices associated with a space ("i,j,k,l"), the list of orbitals that belong to this space ({0,1,2,3,4}), and the spin type (AlphaSpin/BetaSpin).  The only restriction that applies to the list of orbitals is that the entries must be greater or equal to zero.  The orbital list can be noncontiguous and a orbital can be included in two spaces.  However, orbitals that belong to two sets are best treated as a third MO space and by defining appropriate composite spaces.

Composite spaces are defined via `BlockedTensor::add_composite_mo_space` and can combine any number of elementary MO spaces.  For example, the following code defines the spin-free occupied and virtual spaces and a general space ("g" that contains the union of these two spaces:

    BlockedTensor::add_mo_space("o","i,j,k,l",{0,1,2,3,4},SpinFree);
    BlockedTensor::add_mo_space("v","a,b,c,d",{5,6,7,8,9},SpinFree);
    BlockedTensor::add_composite_mo_space("g","p,q,r,s,t",{"o","v"});

The following example defines the core, active, and virtual spaces and from these three composite spaces (general, core + active, active + virtual) are defined.

    BlockedTensor::add_mo_space("c","i,j,k,l",{0,1,2},AlphaSpin);
    BlockedTensor::add_mo_space("a","u,v",{3,4},AlphaSpin);
    BlockedTensor::add_mo_space("v","a,b,c,d",{5,6,7,8,9},AlphaSpin);
    BlockedTensor::add_composite_mo_space("g","p,q,r,s,t",{"c","a","v"});
    BlockedTensor::add_composite_mo_space("ca","m,n",{"c","a"});
    BlockedTensor::add_composite_mo_space("av","e,f",{"a","v"});

Orbital spaces can be reset using the static function `BlockedTensor::reset_mo_spaces()`.

## Building BlockedTensors ##

BlockedTensors can be build using the `BlockedTensor::build()` function.  For example,

    BlockedTensor F = BlockedTensor::build(kCore,"F",{"oo","ov","vv"});

builds a tensor with three blocks.  The `build` function requires to specify the type of tensor (kCore,kDisk,etc.), a label ("F"), and a list of blocks to allocate.  BlockedTensors with blocks of different rank are not allowed:

    BlockedTensor F = BlockedTensor::build(kCore,"H",{"oo","ov","vo","vvvv"});  // Fails at runtime

## Filling up and accessing elements of a BlockedTensor ##

One of the strengths of the ambit library is that it provides a unified interface to various tensor libraries.  In order to maintain generality, the preferred way to access or modify the elements of a tensor is by iterators.  Ambit provides two type of iterator functions for the BlockedTensor class, `iterate` and `citerate`.  The latter is a constant iterator and is not allowed to change the values of the tensor elements.
These iterators take a functor or a lambda with three arguments: 1) the indices of the current element, 2) the spin associated with each index, and a reference to the current element.  For example, to fill up a tensor with random numbers between 0 and 1 we can just pass a lambda that assigns a random number to `value`:

    F.iterate([](const std::vector<size_t>& indices,const std::vector<SpinType>& indices,double& value){
        value = double(std::rand())/double(RAND_MAX);
    });
    F.print(stdout);

## Tensor contractions ##

Ambit has been designed to simplify the evaluation of tensor contractions.  Consider the T1-V contraction found in the T1 residual equations of the CCSD method.  In ambit this contribution can be coded up as

    BlockedTensor T1 = BlockedTensor::build(kCore, "T1", {"ov"});
    BlockedTensor V  = BlockedTensor::build(kCore, "V", {"ovov"});
    BlockedTensor R1 = BlockedTensor::build(kCore, "R1", {"ov"});

    //  Fill T1 and V

    R["ia"] -= T1["kc"] * V["kaic"];

Contractions assume Einstein's notation, where repeated indices that appear only on the right hand side of the equation are summed.  However, Ambit also supports Hadamard indices, that is, contractions with indices that appear both on the left and right of an equation.  For example, the following contraction performs an element-wise multiplication of the tensors `R1` and `Denominator`:

    T["ia"] = R1["ia"] * Denominator["ia"];



