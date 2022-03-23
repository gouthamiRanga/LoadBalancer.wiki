[https://cloud.google.com/compute/docs/disks/add-persistent-disk](https://cloud.google.com/compute/docs/disks/add-persistent-disk)For better understanding do refer here[Here] (https://cloud.google.com/compute/docs/disks/add-persistent-disk)

Create a Disk gcloud compute disks create (DISK_NAME) --type=(DISK_TYPE) --size=(SIZE) --zone=(ZONE)

Resize a Disk: gcloud compute disks resize (DISK_NAME) --size=(SIZE) --zone=(ZONE)

Attach a Disk gcloud compute instances attach-disk (INSTANCE) --disk=(DISK) --zone=(ZONE)