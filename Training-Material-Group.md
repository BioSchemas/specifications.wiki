 # Training Material Group Members
can be found here: https://bioschemas.org/groups/Training

# Current Activities (2026)
Building profiles for learning paths (lead Phil Reed, with Patricia Palagi, Michelle Brazas, Alexandra Smith, Leyla Jael Castro, Alban Gaignard).

- Problem: The TeSS Platform uses Bioschemas to describe training materials and events. There is no schema defined for learning paths (highly curated, usually ordered, collections, arranged into modules/topics. This limits the ability for TeSS to automatically ingest learning paths (for example, Galaxy Training Network use Schema.org `Syllabus` but without the benefits of a Bioschemas profile to show recommended properties and usage, and it does not have a way to show the materials within a path, nor the orderedness of materials.  It limits the export of TeSS and others into knowledge graphs, since there is no standard way to represent such collections in a FAIR way. 
- Solution: Define profiles for `LearningPath` and `LearningPathModule`. Inherit from `CourseInstance` and `Syllabus` as appropriate, and `ListItem` to use the `nextItem` property to capture ordered lists. 
- I have a [sandbox](https://github.com/BioSchemas/LearningPath-sandbox) for the work, started with Alban Gaignard and Leyla Jael Castro at ELIXIR BioHackathon 2025, continued at de.NBI BioHackathon Germany 2025 and in Bioschemas Technical calls. The sandbox includes a class diagram, a Jupyter Notebook, RDF files and README. We have defined two suitable profiles, and populated two real examples (one from life sciences, one cross-domain from Helmholtz). We have built a knowledge graph and can write SPARQL queries for example to identify the materials earlier in the path which form prerequisites. 
- We have a (somewhat dense) report on the BioHackathon Germany <https://doi.org/10.37044/osf.io/un6cd_v1>
- Consultation with the ELIXIR Learning Paths Focus Group in January 2026, they are in approval of the work and made a request that the materials within a module/topic are not always ordered. In ELIXIR learning paths, there are examples where one module contains a choice of materials from different providers, and the learning may choose whichever most suits them. To achieve this, we make the `nextItem` property optional within a list of materials.

## Next steps

- [x] Consult with the wider Bioschemas training group
  - Meeting 2026-03-13: decided to get the high level LearningPath draft prepared first, while we continue to find ways to represent non-linear paths
- [ ] Agree the properties, descriptions, etc for [LearningPath](https://docs.google.com/spreadsheets/d/1nV-UDoAEQeZzWdl4wTG3JZ-yLHVkjEU7US0cNflW-Kw/edit?gid=1471243281#gid=1471243281) 
- [ ] Agree the properties, descriptions, etc for [LearningPathModule](https://docs.google.com/spreadsheets/d/1nV-UDoAEQeZzWdl4wTG3JZ-yLHVkjEU7US0cNflW-Kw/edit?gid=1520957393#gid=1520957393)
- [ ] Begin the process of creating the LearningPath profile in the DDE
- [ ] Begin the process of creating the LearningPathModule profile in the DDE
- [ ] Continue to work on non-linear path (graph) representation for modules and materials
- [ ] Complete the process of creating the profiles in the DDE
- [ ] Next step TBA

# Historical Activities (2022)
Revising Bioschemas specification for Training Materials towards a 1.1 version

# Historical Activities (2017)
Revising Bioschemas specification for Training Materials towards a 0.2 version
