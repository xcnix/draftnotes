# P2PDMA & GPU Direct Storage

[P2PDMA Patch](https://www.phoronix.com/search/P2PDMA)

[NVMe Disk with CMB](https://lwn.net/Articles/931668/)

[Device-initiated I/O](https://lwn.net/Articles/1022718/)

[Why is Peer to Peer DMA so Challenging on Linux?](https://lpc.events/event/9/contributions/617/attachments/705/1303/xdc2020_p2p_dma_v4_20200915_clean.pdf)

As of CUDA 12.8, GDS supports additional peer-to-peer DMA for NVMe devices using upstream kernel PCI P2PDMA infrastructure for x86_64 platforms (local or remote with SNAP). This feature will no longer depend on nvidia-fs.ko or custom patches to nvme.ko. 

- More recently, though, the 6.2 kernel has support for user-space access to P2PDMA.
- P2PDMA is available in the NVMe driver but only devices that have a CMB can be a DMA source or destination.

Supporting P2PDMA for the NVMe persistent memory region (PMR), which is load-store accessible and backed by some kind of persistent data (e.g. battery backed-up RAM), is a possibility on the horizon, though he has not heard of any NVMe PMR drives in development. PMR devices could perhaps overlap the use cases of CXL, he said.  

That means that an NVMe drive that has support for CXL flow-control units (flits) can be plugged into a CXL port and can then be used as a storage device via the NVMe driver on the host. 

Prior to CXL 3.0, doing P2PDMA directly between CXL memory and an NVMe SSD was not really possible because of cache-coherency issues. CXL 3.0 added a way for CXL to tell the CPUs that it was about to do DMA for a particular region of physical memory and ask the CPUs to update the CXL memory from their caches. The unordered I/O (UIO) feature added that ability, which can be used to move large chunks of data from or to storage devices at hardware speeds without affecting the CPU or its memory interconnects. Instead of a storage device, an NVMe network device could be used to move data directly out of CXL memory to the network. 

https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html


[GPU Direct RDMA (P2P DMA) for Device Private Pages](https://lore.kernel.org/dri-devel/20241015152348.3055360-1-ymaman@nvidia.com/)

sudo ./mlnxofedinstall --with-nvmf --with-nfsrdma --enable-gds --add-kernel-support --dkms

update the initramfs

UBUNTU:
$ sudo update-initramfs -u -k `uname -r
$sudo reboot

Redhat/CentOs
$ sudo dracut -f
$ sudo reboot

After reboot. check the path of nvme.ko with

$ modinfo nvme

$ objdump -t /lib/modules/4.18.0-477.27.1.el8_8.x86_64/extra/mlnx-nvme/host/nvme.ko | grep nvme_nvfs


mkfs.ext4 /dev/nvme1n1
mount -o data=ordered /dev/nvme1n1 /mnt/gds/
/usr/local/cuda-12.3/gds/tools/gdsio_verify -f /mnt/gds/gdstest -n 1 -m 0 -s 4k -o 0 -d 0 -t 0
/usr/local/cuda-12.3/gds/tools/gdsio -f /mnt/gds/test -d 0 -w 1 -s 4k -x 0 -i 4K -I 1 -V

echo 1 > /sys/module/nvidia_fs/parameters/dbg_enabled
cat /proc/driver/nvidia-fs/stats

cat /proc/driver/nvidia-fs/peer_distance
cat /proc/driver/nvidia-fs/peer_affinity
cat /proc/kallsyms | grep -i nvfs

[root@node002 src]# ofed_info
MLNX_OFED_LINUX-5.8-3.0.7.0 (OFED-5.8-3.0.7):

if you have the boot drive using nvme, then the driver will be part of initramfs.

1)update-initramfs -u -k uname -r to update the initramfs with the patched
version.

compatible list: https://docs.nvidia.com/networking/display/mlnxofedv583070lts/general+support