Errors faced while performing hands-on exercise:

	1. While deploying function: tried deploying locally developed functions from VSCode command line 
	►    Error: could not find functions after deployment
	► Solution:  setup env variable AzureWebJobsFeatureFlags=EnableWorkerIndexing manually and apply the changes
	This will correct the issue, as we are using python V2 model which uses Decorators in function coding

	2. File upload to a blob, to test a blob_trigger; 
	Error: file upload forbidden
	Solution: the uploader should have the Storage Blob Data Contributor role assigned at resource group level; even the Managed Identity having this access would not help
	
	**** Blob Trigger on Flex Consumption + Python is not working ; tested with temp time trigger which is getting fired.
	Tried & failed Options:
		a. Create new Function: Storage account type (general v2), location: Canada East, add AzureWebJobsStorage variable manually. Adding storage blob owner & storage queue contributor in RG's IAM for specific user id
	Issue: 
	** The Flex Consumption plan only supports the event-based version of the Blob Storage trigger. **
	
	   b.  create an event grid blob trigger function app in Azure with a Storage account type (general v2) , add AzureWebJobsStorage variable manually. Adding storage blob owner & storage queue contributor in RG's IAM for specific user id 
	Error: Delivery is failing 
	
**	Working Option:**
	Create a blob trigger function using python + (Linux) consumption - allowed only through CLI 
** without updating any settings manually [except create a storage account (general v2)]<img width="925" height="628" alt="image" src="https://github.com/user-attachments/assets/8696aca9-d1dc-4ea7-9f10-868f924f8919" />
