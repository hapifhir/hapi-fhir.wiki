# hapi-empi

This is a document describing how the new hapi-empi feature will work.

### Design Principles

1. Read-only hapi-empi Person resources
When empi is enabled on a hapi-fhir server, any Person record in the repository having the "hapi-empi" tag will now effectively be read-only via the FHIR endpoint.  These Person records will be managed exclusively via the hapi-empi REST operations and created and updated automatically via the configured empi rules.

2. Every Patient and Practitioner ("Pat/Prac") in the system will be linked to a Person record unless that Patient or Practitioner has the "no-empi" tag.

3. Every Pat/Prac in the system belongs to at most one Person record.  If matching rules identify two Person records that look like duplicates, it will flag them as such and a manual merge operation will delete one Person record and link the orphans to the other one.

4. The hapi-empi rules will define a single identifier system that holds the enterprise id ("EID").  If a Pat/Prac has an EID, then the Person it links to will always have the same EID.

