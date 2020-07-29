This document describes how to setup your GCP account to use it in BlendNet. Overall the steps are quite the same as in [Google documentation](https://cloud.google.com/deployment-manager/docs/step-by-step-guide/installation-and-setup), but this document is more specific for BlendNet.

## Video reference

Also you can watch video where GCP was used as a provider: https://youtu.be/VGZvweh1tb4?t=201s - it's going through all the steps to setup the GCP, so it could be better than just steps here.

## 1. Login to GCP Console

You will need to have a registered GCP email to activate Console https://console.cloud.google.com/ - login with the existing account or create a new one. If you don't have GCP activated - Google will ask you to enroll to [Free tier](https://cloud.google.com/free). It's free $300 to check the GCP with some limitations (for example cheap CPU's will not be available).

## 2. Create new GCP project

It's a good idea to create the new project and use it for your rendering. Just click on the project name in [Cloud Console](https://console.cloud.google.com/) and use `NEW PROJECT` button to do that.

## 3. Download & setup gcloud sdk

BlendNet reuses logic from the Google provided gcloud SDK to interace with GCP API - so you need to install it on your computer (just follow https://cloud.google.com/sdk/docs/downloads-versioned-archives documentation). After that you will need to initialize it, choose the default project & region/zone. Execute those commands in your terminal:
1. Connect your GCP account and choose the project to use (not needed for those users who enabled "Run `gcloud init`..." flag during installation)
   ```
   $ gcloud init
   ```
2. List the available regions and zones - you can choose the right ones for you - just read about that in google cloud documentation:
   ```
   $ gcloud compute regions list
   $ gcloud compute zones list
   ```
3. Setup your region and zone - both will be used to run the BlendNet Manager and Agents.
   ```
   $ gcloud config set compute/region us-central1
   $ gcloud config set compute/zone us-central1-f
   ```

## 4. Enable Compute API

You will need to enable the Compute API in [Cloud Console](https://console.cloud.google.com/) - just go into `Navigation Menu --> Compute Engine --> VM Instances` and wait until the page will notify you that the operation is completed (should take ~2 mins).

## 5. Done

Now it's done and BlendNet should be able to perform the first render with GCP provider. Default parameters allows to run 1 Manager (1CPU) and 3 Agents (2CPU each) - just about the limit Google gives you by default.

In case you need more - you can go to BlendNet addon settings, check the quotas info and maybe some warnings if the quotas is not good. For example for new projects preemptible CPUs is not available - so you can't use those cheap resources for rendering. And you will need to request to increase [those quotas](https://console.cloud.google.com/iam-admin/quotas/details;servicem=compute.googleapis.com;metricm=compute.googleapis.com%2Fpreemptible_cpus) to some required value (and most probably had a conversation with sales about that).

## Addon: useful gcloud commands

* Command `gcloud init` will allow to initialize the configuration the first time
* Command `gcloud compute regions list` will show the available regions
* Command `gcloud config set compute/region us-central1` will set the region to "us-central1"
* Command `gcloud compute zones list` will show the available regions
* Command `gcloud config set compute/zone us-central1-f` will set the zone to "us-central1-f"
* Command `gcloud info` should print out where SDK is installed
* Command `gcloud auth list` should show the currently selected account
* Command `gcloud compute instances create test-instance` should actually create a new instance (you
can check that using google cloud web console at https://console.cloud.google.com/compute/instances)
* Command `gcloud compute instances delete test-instance` should actually delete the instance
* Command `gsutil mb gs://test-bucket-jsfkhbqfhbqw` should create a test bucket
* Command `gsutil rm -r gs://test-bucket-jsfkhbqfhbqw` should clean and delete the test bucket