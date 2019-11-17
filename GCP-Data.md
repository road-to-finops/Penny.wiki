To bring in your GCP Data to your athena data you need to setup billing into a GCP bucket first. Then we can pull this to s3.

1. Within gcp setup billing to a file in csv

Make sure to make a not of the bucket name you use for later
[Export Billing Data to a File  |  Cloud Billing  |  Google Cloud](https://cloud.google.com/billing/docs/how-to/export-data-file)

2. Get GCP Access key

You will need to generate a GCP access key which has access to the bucket you created for your billing data. Make a note of this for the next step.

3. Update the terraform

In your terraform open the **varibles.tf**  add the name of your bucket in the quotes and your GCP API key.

4. Update your terraform

We need to update your terraform to now get your gcp data.
```
terraform init
terraform plan
terraform apply
```
5. Create your gcp table
In aws run the 'gcp.sql' query to create your azure table, you must rename the bucket to your penny bucket. See below if you need guidance. 

[Getting Started - Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/getting-started.html)


Every day a lambda function will trigger to collect your gcp billing data.