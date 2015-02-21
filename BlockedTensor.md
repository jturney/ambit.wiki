# Introduction #
The BlockedTensor class extends the capabilities of the Tensor class by adding semantic information about the tensor indices and stores a collection of tensors that represent blocks of a larger tensor.

## Defining orbital spaces ##

Orbital spaces can be created with the class static functions `BlockedTensor::add_mo_space` and `BlockedTensor::add_composite_mo_space`.  For example, the following code defines the space of alpha occupied ("o") and virtual ("v") orbitals:

    BlockedTensor::add_mo_space("o","i,j,k,l",{0,1,2,3,4},AlphaSpin);
    BlockedTensor::add_mo_space("v","a,b,c,d",{5,6,7,8,9},AlphaSpin);

`BlockedTensor::add_mo_space` will also require a list of indices associated with a space ("i,j,k,l"), the list of orbitals that belong to this space ({0,1,2,3,4}), and the spin type (AlphaSpin/BetaSpin).

Composite spaces can be defined via `BlockedTensor::add_composite_mo_space`.  For example, the following code defines the occupied and virtual spaces and a general space ("g" that contains the union of these two spaces:

    BlockedTensor::add_mo_space("o","i,j,k,l",{0,1,2,3,4},AlphaSpin);
    BlockedTensor::add_mo_space("v","a,b,c,d",{5,6,7,8,9},AlphaSpin);
    BlockedTensor::add_composite_mo_space("g","p,q,r,s,t",{"o","v"});

Orbital spaces can be reset using the static function `BlockedTensor::reset_mo_spaces();`.