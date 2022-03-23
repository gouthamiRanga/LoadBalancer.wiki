1.Compute

gcloud compute instances create vm-prevm --preemptible --zone us-central1-a

# List Preemptible vm's
gcloud compute instances list --filter="PREEMPTIBLE:true"