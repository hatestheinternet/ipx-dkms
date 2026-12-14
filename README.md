# ipx-dkms

Combined with `debuild`, this repository ~~will~~ should check out [pasis' IPX repository](https://github.com/pasis/ipx) and use it to create a DKMS-aware .deb so the module will always work as kernels update. It will also forcibly load the module on boot because I don't 100% know if auto-loading will work down the road.

