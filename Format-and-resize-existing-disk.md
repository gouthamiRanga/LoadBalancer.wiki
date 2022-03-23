sudo apt install cloud-guest-utils -y

sudo growpart /dev/sda 1

 # This device id may change, do refer to the documentation mentioned here[here](https://cloud.google.com/compute/docs/disks/add-persistent-disk)

sudo resize2fs /dev/sda1