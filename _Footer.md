# hapi-empi

This is a document describing how the new hapi-empi feature will work.

## Design Principles

Below are some simplifying principles hapi-empi enforces to ensure data integrity.

1. Read-only hapi-empi Person resources
When empi is enabled on a hapi-fhir server, any Person record in the repository having the "hapi-empi" tag will now effectively be read-only via the FHIR endpoint.  These Person records will be managed exclusively via the hapi-empi REST operations and created and updated automatically via the configured empi rules.

1. Every Patient and Practitioner ("Pat/Prac") in the system will be linked to a Person record unless that Patient or Practitioner has the "no-empi" tag.

1. Every Pat/Prac in the system belongs to at most one Person record.

1. The hapi-empi rules will define a single identifier system that holds the enterprise id ("EID").  If a Pat/Prac has an EID, then the Person it links to will always have the same EID.

1. Two different Person resources cannot have the same EID.

1. Pat/Prac resources are only ever compared to Person resources via this EID.  For all other matches, Patient resources are only ever compared to Patient resources and Practitioner resources are only ever compared to Practitioner resources. 

## Rules

1. hapi-empi rules are managed via a single json document.  This document contains a version.  Links in the system derived from these rules are marked with this version.  

## Links

1. When a new Pat/Prac resource is created/updated then it is compared to all other Pat/Prac resources in the repository.  The outcome of each of these comparisons is either NO_MATCH, PROBABLE_MATCH or MATCHED.  

1. If there are no MATCHED and no PROBABLE_MATCHED outcomes, then a new Person record will be created and linked to that Pat/Prac.  All demographic data will be copied from the Pat/Prac to the Person, including identifiers.

1. If all of the MATCHED Pat/Prac resources are already linked to the same Person, then a new Link will be created between that Pat/Prac and that Person and set to MATCHED.

1. If the MATCHED Pat/Prac resources are already linked to more than on Person, hapi-empi will link the Person with the strongest match and mark those two Person resources as a POSSIBLE_DUPLICATE.  These will be manually reviewed later and merged if necessary.

1. When the outcome is MATCHED, it is linked to a Person record.  In the case of PROBABLE_MATCH, it is not linked to a Person record, and it is expected that manual review will either change the outcome to either NO_MATCH or MATCHED.

1. If a Pat/Prac matches more than one Person If such matches suggest that two Person resources are in fact the same, hapi-empi will flag them as such and a manual merge operation will either delete one Person record and link the orphans to the other one.