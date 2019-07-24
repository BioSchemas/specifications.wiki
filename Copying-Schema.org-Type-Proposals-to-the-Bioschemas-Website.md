Currently the process for getting a type/property definition from the (Bioschemas)Schema.org development [site](http://bio.sdo-bioschemas-227516.appspot.com) to the Bioschemas [website](https://bioschemas.org/types/drafts) is a manual process. The styling on the Bioschemas website has been modified to use the same CSS Class definitions as are found in the Schema.org HTML table. The steps below ensure that the links within the page work correctly once deployed on the Bioschemas site.

Details of how to develop a type on the (Bioschemas)Schema.org development site can be found [here](Extending-Schema.org)

## Steps to Follow

1. Copy type definition text into the YAML `description` property at top of the file
1. Ensure that the hierarchy is defined correctly in the YAML `hierarchy` property
1. Increase the version number by 0.1 in the YAML `version` property
1. Copy the HTML definition table from the Schema.org web page source to the body of the file
1. Add bsc_type to the HTML table CSS class definition
1. Search for `http://bio.localhost:8080/` (or `http://bio.sdo-bioschemas-227516.appspot.com/` if doing this online), and perform one of the following actions:
   - For types, replace with `/` meaning that it becomes a link to the type, e.g. `http://bio.localhost:8080/BioChemEntity` becomes `/BioChemEntity`;
   - For properties, replace with `#` meaning that it becomes a link within the page which will not actually be defined, e.g. `http://bio.localhost:8080/boundMolecule` becomes `#boundMolecule`;
1. Replace `http://pending.localhost:8080/` with `http://pending.schema.org/`
1. Replace `./` with `http://schema.org/` so that schema terms have the correct base URL
1. Replace `class="localLink" href="` with `class="localLink" href="http://schema.org`
1. Replace `/docs/` with `http://schema.org/docs/`


