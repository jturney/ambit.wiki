# Connecting Ambit to Psi4

These instructions explain how to connect a [Psi4](https://www.github.com/psi4/psi4public) plugin to a serial version of Ambit.

* Compile and install Ambit. The default installation directory is `/usr/local/ambit`
* Create a new Psi4 plugin `psi4 --new-plugin ambit_test`. Naming the plugin whatever you like.
* Modify the plugin `Makefile`. To the `INCLUDES` variable append `-I/usr/local/ambit/include` and to the `PSIPLUGIN` variable append `-L/usr/local/ambit/lib -lambit` 

You can test your plugin with the following code snippet.

    ambit::initialize(Process::arguments.argc(), Process::arguments.argv());

    {
        using namespace ambit;
        Tensor A = Tensor::build(kCore, "A", {5,5});
        A.print(stdout);
    }

    ambit::finalize();

This should print a 5 by 5 matrix of zeros.