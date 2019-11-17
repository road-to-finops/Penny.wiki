# Azure

To bring your EA Azure billing data into your Athena setup please follow the instructions below. 

1. Login to your EA Portal and get your access keys

Get your **Enrollment Number** and save it locally 
[Enrollment](https://ea.azure.com/manage/enrollment)

Get your Enrollment Access Key from the API key location

[Download Usage Keys](https://ea.azure.com/report/downloadusage)


2. Add to terraform

In your terraform open the **varibles.tf** and add your two login parts in the quotes.

3. Update your terraform

We need to update your terraform to now get your azure data.
```
terraform init
terraform plan
terraform apply
```
4. Create your azure table
In aws run the 'azure_billing_tabel.sql' query to create your azure table. See below if you need guidenece. 

[Getting Started - Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/getting-started.html)


Every 2nd of the month a lambda function will trigger to collect your azure billing data

Read about the billing data on my blog here
https://stephaniegooch.wixsite.com/roadtofinops/post/automate-retrieving-your-azure-billing-data