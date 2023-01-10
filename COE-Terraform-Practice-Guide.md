## Usage Guide

### Description
As mentioned in the readme, this repository should be the the starting point for any infrastructure related tasks done within GCP.
One should fork this repository to start working on the development of GCP infrastructure.
This repository helps you with -
* Setting up initial structure for your TF project.
* Provide you with various modules that can be used in a plug and play fashion.
* Does static code analysis for TF code.
* Does format and validation testing of your TF code.
* Promotes collaboration to develop new modules and have them committed in this base repository.

### Get Started
Once any project kicks off, the TPM/Tech lead should fork this repository, this will ensure the tests that are configured to ensure proper usage of TF code within SpringML is ensured. 

None of the code written within/as part of the forked repository will be executed by a user except the steps performed within the **bootstrap** folder. To know more about what is the purpose of bootstrap, please read the documentation [here](https://github.com/terraform-google-modules/terraform-google-bootstrap). 

All the cloudbuild related files should be kept under the **cloudbuild_config** folder. 

If any module is not used as part of the project, please delete that module from your project's forked repository.

### Contributing
To contribute to this project's modules, please write your module in your own forked repository, create a pull request to the main branch, make sure the tests passes, and put **capt2101akash** as the reviewer. Everyone is welcome to contribute to this repository as there are multiple modules that we can develop as part of the SpringML's google terraform module database. This can help others too to utilize this repository effectively and reduce the extra effort.

### Issues
There will be cases where some module's configuration might not be clear (however, I have tried to provide everything in each module's readme). Please raise an issue ticket within this repository and it will be addressed within 1 business day.





