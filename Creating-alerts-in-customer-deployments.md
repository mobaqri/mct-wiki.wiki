## Creating alerts in customer deployments 

 1. New Deployments: We will be writing ARM (Azure Resource Manager) templates to create alert during deployments as they can be seamlessly integrated with our current deployment ARM template. We can link them as our main ARM template and pass required parameters from the main template.
 2. Upgrading existing deployments: ARM templates created for new deployments can be called from our upgrade scripts as well.