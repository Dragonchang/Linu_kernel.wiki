# 1. 环境的准备  
   ### 1.1. Ubuntu 14.04  
   ### 1.2. [qemu代码下载](https://sourceforge.net/projects/kvm/files/latest/download?source=files)  
   ### 1.3. [linux 代码下载](https://www.kernel.org/pub/linux/kernel/v3.x/linux-3.4.1.tar.gz)  
   ### 1.4. [busybox代码下载](http://busybox.net/downloads/busybox-1.22.1.tar.bz2)  

# 2.安装工具和编译kernel  
   ### 2.1 参考[KVM安装与启动过程说明](http://royluo.org/2014/06/15/kvm-install-1/)编译和安装qemu. 在Ubuntu 14.04上需要合入[patch](http://git.qemu.org/?p=qemu.git;a=commit;h=8bacde8d86a09699207d85d4bab06162aed18dc4)才能编译通过.  
   ### 2.2参考[KVM安装与启动过程说明-Kernel源码编译方式](http://royluo.org/2014/06/16/kvm-install-2/)编译kernel代码和busybox的代码.
   ### 2.3 busybox构建initramfs脚本  
   /build-run/busybox-1.22.1/_install/etc/init.d/rcS
```python
#!/bin/sh
#将proc文件系统挂载到/proc目录，因为很多应用程序会使用到/proc中的信息，不挂载会导致各种异常
mount -t proc none /proc
#将sys文件系统挂载到/sys目录，因为很多应用程序会使用到/sys中的信息，不挂载会导致各种异常
mount -t sysfs none /sys
#mdev是busybox自带的一个udev，用于系统启动和热插拔或动态加载驱动程序时，自动产生设备节点，这句话如果不加上则需要手动mknod来挂载设备节点
/sbin/mdev -s
```

   /build-run/build-initrd.sh
```python
#!/bin/sh
#定义变量
KERNEL=$(pwd)
BUSYBOX=$(find busybox* -maxdepth 0)
LINUX=$(find linux* -maxdepth 0)
#通过cpio创建镜像
cd $BUSYBOX/_install
find . | cpio -o --format=newc > $KERNEL/rootfs.img
cd $KERNEL
#通过gzip创建zip镜像
gzip -c rootfs.img > rootfs.img.gz
```
    通过busybox中的cpio 工具生成rootfs.img.gz  
# 3.运行
   /build-run/run.sh
```python
#!/bin/sh
#定义变量
LINUX=$(find linux* -maxdepth 0)
BUSYBOX=/usr/local/kvm/bin/qemu-system-x86_64
#启动qemu
/usr/local/kvm/bin/qemu-system-x86_64   -kernel linux-3.4.1/arch/x86_64/boot/bzImage -initrd rootfs.img.gz -append "root=/dev/ram rdinit=sbin/init noapic"
```
# 4.debug  
### 4.1 在kernel代码中添加debug信息,比如:  

```python
asmlinkage void __init start_kernel(void)
{
	dump_stack();
	printk(KERN_EMERG "**********************zfl-start_kernel begin******************\n");
}
```  

### 4.2 make bzImage编译打包kernel  

```python
make bzImage
```

    ### 4.3 运行抓取log  
        通过 dmesg >log.text命令抓取kernel log,通过vi 工具查看log进行分析,如图:  
        [trace](https://github.com/Dragonchang/Linu_kernel/blob/master/wiki_file/2017-06-09%2011:14:45%20%E7%9A%84%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png)
    