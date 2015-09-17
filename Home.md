How to load linux  
1) Prepare a 2GB (or more) SD with three formatted partitions:  
      first MUST be of 64MB, FAT32 type (fdisk id=0x0c)  
      second is 128MB, swap (id=0x82 )  
      third is ext3 , using all SD from second part (id=0x83)  
2) Copy the kernel images in first partition  
2) untar the root filesystem in third partition  
3) Boot normally then launch haret.exe from SD (first partition)  
4) When the linux-system is up, log in as root  
5) copy u-boot in nand flashcp  
        "flashcp /boot/u-boot.nand-64M-300MHz /dev/mtd0"  

Be careful: if loading u-boot fails you have to solder JTAG and recover N300