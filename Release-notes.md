# Release Notes

L4Re releases are available from the [L4Re download page](http://l4re.org/download.html).

## Release 2016082114 (r72) :: 22.08.2016

This release adds support for the MIPS64 architecture.

Moreover, the release comprises the following changes and new features:

* New ARM BSP for NXP i.MX6UL
* L4Linux has been updated to L4Linux-4.7 (r54)


## Release 2016052710 (r70) :: 27.05.2016

This release adds support for Imagination Technologies' MIPS
architecture, including support for [MIPS' virtualization architecture VZ](http://imgtec.com/mips/architectures/virtualization/)
to run virtual machines. The userspace virtual machine monitor supports running
Linux guests. MIPS support for the L4Re system is currently available for
MIPS32; MIPS64 is about to follow. The MIPS port is supported by
 [Imagination Technologies](http://imgtec.com/).

Moreover, the release comprises the following changes and new features:

* Conversion of the debugging interface to a capability-based interface.
  To use JDB functionality user programs need to possess the 'jdb'
  capability.
* New ARM BSPs
    * NXP Layerscape LS1021A
    * i.MX28
* MIPS BSPs
    * Malta
    * Sead3
    * Ci20
    * Baikal-T
* The vCPU data structures have been revised in an ABI visible way.
* Added a re-attach call to allow for atomic detach/attach of IRQs without
  loosing interrupts
* A new portable virtual machine monitor called 'uvmm' with support for
  ARM and MIPS virtualization technology
* A virtio-based peer-to-peer network component called 'virtio-net'
* L4Linux has been updated to L4Linux-4.6 (r52)
* Updates of 3rd party libraries
* Documentation improvements
