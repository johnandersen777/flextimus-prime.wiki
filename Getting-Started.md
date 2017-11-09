## Cloning

```console
git clone --recursive https://github.com/pdxjohnny/flextimus-prime
```

##  Building STM32 QEMU

```console
cd src/qemu/stm32
git submodule update --init dtc pixman
./configure --python="$(which python2)" --target-list="arm-softmmu"
make -j $(((nproc)+1))
```