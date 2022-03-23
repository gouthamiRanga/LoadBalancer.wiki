sudo lsblk
sudo mkfs.ext4 -m 0 -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdc
sudo mkdir -p /softwares/
sudo mount -o discard,defaults /dev/sdc /softwares/