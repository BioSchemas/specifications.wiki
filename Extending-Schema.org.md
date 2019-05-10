Bioschemas intends to have a hosted extension of Schema.org. 

The purpose of this page is to document the process for developing that extension.

## Resources

- [Blog](https://dataliberate.com/2016/02/10/evolving-schema-org-in-practice-pt1-the-bits-and-pieces/) with overview of process
- [gcloud documentation](https://cloud.google.com/sdk/docs/)
  - [gcloud command line tools](https://cloud.google.com/sdk/gcloud/)
- [Deployment on gcloud](http://sdo-bioschemas-227516.appspot.com/)  
  - For write access request permission from Alasdair or Leyla
  - bio extension available at http://bio.sdo-bioschemas-227516.appspot.com/

## Setting up your development environment

- Install [gcloud](https://cloud.google.com/sdk/docs/): note that we are currently working with python 2.7
- Checkout [schemaorg](https://github.com/BioSchemas/schemaorg) repository: note do not work on master as this repository is synchronised with the main schema.org repository
- Change to your newly checked out repository

## Developing locally

- Setup your cloud SDK to use python 2.7
`export CLOUDSDK_PYTHON=python2.7`
- Run the cloud app, execute the following command from directory that contains the schemaorg directory
`dev_appserver.py schemaorg`

By default, the app will be available from http://bio.localhost:8080/

Note that if you are working in the bio extension, then you will need to disable the host checking flag. Use the following form of the command.
`dev_appserver.py schemaorg --enable_host_checking 0`

## Regularly used gcloud commands

- Deploy code to app engine  
`gcloud app deploy app.yaml  --project sdo-bioschemas-227516`
- View deployment  
`gcloud app browse --project=sdo-bioschemas-227516`
- Follow logs  
`gcloud app logs tail -s default`

Note that gcloud only permits 15 versions of the app to be deployed. Old versions should be regularly removed. This can be done through the [online dashboard](https://console.cloud.google.com/appengine/versions?project=sdo-bioschemas-227516&serviceId=default&versionssize=50).
