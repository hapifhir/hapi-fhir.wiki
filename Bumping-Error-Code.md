# Bumping Error Code Value in HAPI FHIR

## Active changes
| status | code value | dev name | hapi branch |
|--------|---------|----------|-------------|
| merged | 2141 | Steven Li | 4030-bulk-export-to-support-fhir-basepatientid$export-endpoint |
| pending | 2144 | Ken | khs-20220927-mutator-remove |
| pending | 2145 | JA | ja_20220926_sharded_db |
| merged | 2146 | Samuel Lee | 4133-extend-$member-match-to-validate-matched-patient |
| pending | 2147 | Samuel Lee | 4153-extend-$member-match-operation-to-store-consent-resource-if-matched |
| marged | 2148-2151 | JA | ja_20220621_add_r4b |
| pending | 2152-2153 | KS | ks-20221020-migrate-lock-simple |
| merged | 2154-2199 | JA | ja_20221101_4206_concept_reindex_job_fails |
| merged | 2200-2206 | JA | Path-Check-cache-service-loaders |
| pending | 2207 | Karneet Kaur | 4281-bundle-does-not-throw-an-error-when-multiple-matches-are-found-for-a-conditional-url |
| cancelled | 2208 | Ken Stevens | km-20220825-resource-persistence-interface |
| pending | 2209-2212 | ND | nd-mongo-combo-unique |
| pending | 2213-2214 | David Otasek | do-bump-core-version-5-6-84 |
| pending | 2215-2217 | LS | 4309-breaking-up-package-installer-svc |
| merged | 2218 | Juan | issue-4156-one-source-record-can-be-matched-with-two-golden-record-creating-two-match-links |
| merged | 2219 | Steven Li | 4312-add-support-for-member-identifier-parameter-return-from-$member-match-operation |
| pending | 2220 | LS | 4309-breaking-up-package-installer-svc |
| merged | 2221 | Cherry | 4351-member-match-operation-returns-success-for-non-existing-ids |
| merged | 2222 | Steven Li | 4360-bulk-export-questionnaireresponses-should-get-picked-when-author-is-not-empty |
| pending | 2223 | James Agnew | ja_20220926_sharded_db |
| pending | 2224-2225 | Jonathan Percival | clinical_reasoning_module_j |
| merged | 2226 | Juan | jv-hl7v2-refactor-sprint-1 |
| pending | 2227 | Cherry Xia | 4427-export-poll-status-post-request-failed-with-null-pointer-exception |
| pending | 2228-2229 | Michael Buckley | mb-phi-logging |
| pending | 2230-2231 | Michael Lawley | ml_20230106_enforce_operation_parameter_cardinalities |
| pending | 2232 | Leif Stawnyczy | 4309-breaking-up-package-installer-svc |
| merged | 2233 | Juan | issue-4426-add-sorting-to-mdm-queries |
| pending | 2234-2259 | Mark Iantorno | [checkstyle_cleanup](https://github.com/hapifhir/hapi-fhir/tree/checkstyle_cleanup) |
| pending | 2260-2264 | James Agnew |  |
| pending | 2265-2266 | Mark Iantorno | [checkstyle_cleanup](https://github.com/hapifhir/hapi-fhir/tree/checkstyle_cleanup) |
| merged | 2267      | Luke deGruchy | [ld-20230130-subscription-cross-partition-custom-interceptor-put-update-error-hapi-2010](https://github.com/hapifhir/hapi-fhir/pull/4484) |
| pending | 2268-2270 | Juan Marchionatto | issue-4486-mdm-inconsistent-possible-match-score-values |
| pending | 2271      | Luke deGruchy | [ld-20230201-bulk-export-scheduled-delete-completely-non-functional](https://github.com/hapifhir/hapi-fhir/pull/4492) |
| pending | 2272 | Leif | 4441-rel_6_4-bad-references-creation-bug |
| pending | 2274 | tadgh | 4415-prevent-column-names-beginning-with-an-underscore |
| pending | 2275-2278 | Jonathan Percival | feature/cr-caregaps-integration |
| pending | 2279 | Sam Gunter | 3231-conditional-updates-r4-spec |
| pending | 2280 | Gary Graham | rel_6_4 |
| merged | 2281 | Nathan Doef | nd-20230228-postgres-migration-failure |
| pending | 2282 | Steven Li | 4618-refactor-searchparamwithinlinereferencesextractor-to-create-a-interface-and-a-base-class |
| pending | 2283-2290 | James | ja_20230221_uplift_refchains |
| pending | 2291-2299 | Luke | 4289-mdm-link-history-rest-jpa |
| pending | 2300 | Etienne Poirier | 4504-resource-submitted-pipeline-is-lost-when-pipeline-encounters-an-issue |
| pending | 2301 | Chalma Maadaadi | feature/cr-caregaps-integration |
| pending | 2302 | Justin McKelvy | bug-cql-engine-paging |
| pending | 2303 | Etienne Poirier | 4504-resource-submitted-pipeline-is-lost-when-pipeline-encounters-an-issue |
| pending | 2304 | Ian Marshall | 4610-enable-partitioning-in-bulk-export |
| pending | 2305 | Nathan Doef | nd-20230322-nonexistant-sp |

HAPI-FHIR uses an error tracking strategy where a unique code value is associated with a particular line of code that throws an error. The number increments as new lines of errors are added.

## Process
If you're adding new lines of code that throws errors and uses `Msg.code`, please update this table in a new column with the latest code value you have used up to, your name, status of the MR, and the branch it's in.