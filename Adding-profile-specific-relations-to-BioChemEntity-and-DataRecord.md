# Status

I'm (@justinccdev) writing out this document to try and get it straight in my head as to how we are adding Bioschemas specific relations to the `BioChemEntity` and `DataRecord` types, as this is particularly important both for publishers or generic life sciences data such as the [InterMine](http://intermine.org) platform and general life sciences search applications such as [Buzzbang](https://github.com/justinccdev/bsbang-crawler).  As such, it is partial and incomplete, and may be repeating stuff already known or need correction, so if you like, please feel free to edit this document in whatever way necessary and add yourself as a contributor.

# Contributors 

* [Justin Clark-Casey](http://justincc.org)
* Everybody who contributed to the discussions or examples linked by this doc

# Introduction

[Bioschemas](http://bioschemas.org) is an initiative to embed [schema.org](https://schema.org)-like metadata in webpages.  This will promote use-cases such as improved findability of life sciences information.

Many of the Bioschemas [specifications](http://bioschemas.org/specifications/) use existing schema.org types such as `DataCatalog` and make them suitable for Bioschemas purposes by making certain relations mandatory, controlling their cardinality, etc.  However, [`BioChemEntity`](http://bioschemas.org/types/BioChemEntity/specification/) and [`DataRecord`](http://bioschemas.org/types/DataRecord/specification/) are new types designed specifically for the life sciences (there is also `LabProtocol` but I'm not so familiar with that so we won't further discuss it here).  These are types that aim to describe biological and chemical entities, and the data records associated with them.

The common relations on `BioChemEntity` and `DataRecord` are generic (*contains*, *isContainedIn*, *isBasisFor*) etc.  How do we specify that a particular `BioChemEntity` is a protein, or that a particular `DataRecord` is for a sample?  Furthermore, how do we then give a protein `BioChemEntity` protein-specific relations such as amino acid sequence, or a sample `DataRecord` diagnoses available?

# Specifying the type of a `BioChemEntity` or `DataRecord`

For the first question, in `BioChemEntity` we are using the schema.org `Thing.additionalType` relation, where the URL is an ontology term denoting the entity.  For a protein `BioChemEntity` this is something like

```
{
    "@context": "http://schema.org",
    "@type": "BioChemEntity",
    "additionalType": "http://semanticscience.org/resource/SIO_010043",
    "identifier": "P00519",
    "name": "ABL1",
    ...
}
```

In this case, `http://semanticscience.org/resource/SIO_010043` is a Semanticscience Integrated Ontology (SIO) term for protein.  See [here](https://github.com/BioSchemas/specifications/blob/master/Protein/examples/ProteinEntity_jsonld.json) for a more extensive protein example.

For a `DataRecord` the type is denoted by a `Thing.mainEntity`, its relation to the thing that its about (often a `BioChemEntity`). Something like

```
{
  "@type": "DataRecord",
  "@id": "http://www.identifiers.org/uniprot/P00519",
  "identifier": "P00519",
  "mainEntity": {
    "@type": "BioChemEntity",
    "additionalType": "http://semanticscience.org/resource/SIO_010043",
    "identifier": "P00519",
    "name": "Tyrosine-protein kinase ABL1"
}
```

There are mechanisms for linking `DataRecords` to `BioChemEntities` rather than embedding a `BioChemEntity` through [JSON-LD's @id mechanism](https://stackoverflow.com/questions/34761970/schema-org-json-ld-reference/34776122#34776122).  For a more extensive but slightly out-of-date DataRecord example see [this page](https://github.com/BioSchemas/specifications/blob/master/DataRecord/examples/uniprot_jsonld.json).

# Specifying relations for a particular type (profile) of `BioChemEntity` or `DataRecord`

So once we know the type (profile) or a `BioChemEntity` or `DataRecord`, how do we give it protein or sample specific relations (for example)?  Whilst there has been [extensive](https://lists.w3.org/Archives/Public/public-bioschemas/2017Nov/0076.html) [discussion](https://lists.w3.org/Archives/Public/public-bioschemas/2017Nov/0001.html) on this question, I (justinccdev) don't believe it has yet been fully resolved.  The 2 main alternatives are

## 1. Use the `BioChemEntity.additionalProperty` and `DataRecord.additionalProperty` mechanisms

The `BioChemEntity` and `DataRecord` Bioschemas types already have an `additionalProperty` relation which is designed for adding arbitrary relations.  For instance, a samples `DataRecord` that wanted to add a diagnosis available relation may have the form

```
{
  "@context": "http://schema.org",
  "@type": ["DataRecord"],
  "additionalProperty": [
    {
      "@type": "PropertyValue",
      "name": "diagnosis_available",
      "value": "urn:miriam:icd:C00-C97",
      "valueReference": [
        {
          "@type": "CategoryCode",
          "name": "Malignant neoplasms",
          "url": "http://purl.bioontology.org/ontology/ICD10/C00-C97.9",
          "codeValue": "C00-C97.9"
        }
      ]
    }
  ]
}
```

The possible pros of this approach are that:
* It's the easiest one where biobanks (hosting samples) can publish information.  They don't have to agree on any pre-defined terms.
* All information is in the document itself.  Links can be present but we don't rely on them to furnish useful data (unlike the Linked Data approach).

Possible cons:
* It doesn't allow easy use of existing validation tools for relations allow by a particular Bioschemas BioChemEntity profile (e.g. protein)
* Information ends up being repeated (e.g. category code name)
* Adding information in other languages (e.g. translations of category code name) inflates file sizes.

# 