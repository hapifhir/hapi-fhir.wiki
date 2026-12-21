# Bumping Error Code Value in HAPI FHIR
GL-9510-batch2-redelivery-lock
## Active changes
| status  | code value | dev name | hapi branch |
|---------|---------|----------|-------------|
| pending | 3107 | James | ja_20261221_improve_threadpoolutil |
| pending | 3106 | Justin D | jd-20261215-F303-history-count-cache-partition |
| pending | 3103-3105 | Volodymyr Korzh | F299-undo-merge-verify-partition-and-authorization |
| pending | 3101-3102 | leif | 8989-do-not-do-partial-searches |
| merged | 3099-3100 | Gary | 8968-sync-mdm-clear |
| pending | 3093-3098 | tadgh | 8968-sync-mdm-clear |
| merged | 3091-3092 | Volodymyr Korzh | 8956-type-and-system-level-expunge-ignores-the-request-partition |
| pending | 3090 | leif | 8872-allow-preresolving-chained-sp-for-any-case |
| pending | 3085-3089 | Patrick W | 8027-baseline-version-keep-ddl-init |
| pending | 3080-3084 | juan | 8876-a-failed-or-cancelled-valueset-pre-expansion-job-leaves-the-valueset-at-expansion_in_progress | 
| cancelled | 3079 | Martha | 9636-expand-pre-expanded-valueset-on-citus |
| pending | 3078 | juan | 8876-a-failed-or-cancelled-valueset-pre-expansion-job-leaves-the-valueset-at-expansion_in_progress | 
| pending | 3077 | leif | (8815-mdm-parallelprocessing) | 
| pending | 3076 | james | ja_20261117_restore_export_poll_error_checking | 
| pending | 3075 | juan | 8853-terminology-jobs-in-storing-transaction |
| pending | 3074 | leif | (8838-unknown-code-system-not-invalid) |
| pending | 3072, 3073 | leif | (8815-mdm-parallelprocessing) | 
| pending | 3071 | Ivan | 8803-reject-cds-hooks-request-with-mismatched-hook |
| merged | 3070 | Martha | 8415-not-in-filter-undecided-membership |
| merged | 3069 | James | ja_20261025_limit_request_size |
| merged | 3067-3068 | Ken | GL-9454-validate-returns-http-500-relaying-the-r |
| merged | 3066 | Martha | 8415-not-in-filter-undecided-membership |
| merged | 3064-3065 | James | ja_20261006_combo_tags |
| pending | 3062, 3063 | Jason R | jr-20261006-multi-thread-mdm |
| merged | 3061 | Martha | 8402-remote-terminology-operations-keep-version
| merged | 3054-3060 | Juan | 7881-spring-boot-4
| pending | ~~3048, 3049,~~ 3050, 3051, 3052, 3053 | leif | 8383-bulk-export-output-formats |
| merged | 3047 | Martha | 8321-race-condition-terminology |
| pending | 3044-3046 | Juan | 8317-mdm---support-multiple-eids-for-a-single-resource-type |
| pending | 3043 | granadacoder | feature/jackson-tools-three-infusion-1 |
| pending | 3031-3042 | Leif | 8228-whitelistpackageloader |
| merged | 3030 | Aditya | 8232-cds-hook-prefetch-template-resolution-doesnt-resolve-values-from-resolved-prefetch |
| pending | 3028, 3029 | Leif | 8228-whitelistpackageloader |
| merged | 3027 | Leif | 8226-with-delete-cascade |
| dropped | 3026 | Jason R | jr-20260806-manage-subscription-permission |
| merged | 3024-3025 | Tyner | ehp_20260324_p2p_ingestion_in_patientid_mode2 |
| pending | 3023 | emre | emre_megascale-merge-resource-limit-count_fix |
| pending | 3021-3022 | James | ja_20260722_rework_search |
| pending | 3017-3020 | tadgh | GL-9002-batch-channel-producer-send |
| pending | 3016 | james | ja_20260707_rework_searchbuilder |
| merged | 3009-3015 | emre | emre_megascale-merge-undo-patient-id-mode |
| merged | 3008 | patrick-werner | 7881-spring-boot-4 |
| merged | 3003-3007 | patrick-werner | parent-child-expansion-filtering |
| pending | 2997-3002 | granadacoder | feature/jackson-tools-three-infusion-1 |
| merged | 2996 | Tyner | ehp_20260324_p2p_ingestion_in_patientid_mode2 |
| merged | 2995 | Tyner | ehp_20260324_p2p_ingestion_in_patientid_mode2 |
| merged | 2994 | martha | 7954-fix-package-install-non-canonical-additional-resource-folders |
| pending | 2993 | james | ja_20260614_valuseset_expansion_batch2 |
| pending | 2992 | emre | emre_gl8932 |
| pending | 2986-2991 | james | ja_20260614_valuseset_expansion_batch2 |
| pending | 2985 | emre | emre_gl8932 |
| pending | 2980-2984 | James | ja_20260619_chunk_terminology_file_upload |
| pending | 2976-2979 | James | ja_20260529_import_icd |
| pending | 2974-2975| emre | emre-merge-megascale-patient-id |
| pending | 2973| Volodymyr | vk-compressed-token-indexing |
| pending | 2962-2972 | James | ja_20260529_import_icd |
| pending | 2961 | Patrick W | 8027-baseline-version-keep-ddl-init |
| pending | 2959-2960 | James | ja_20260501_loinc_loading |
| pending | 2957-2958 | Patrick W | 8027-baseline-version-keep-ddl-init |
| pending | 2956-2956 | James | ja_20260501_loinc_loading |
| merged | 2955 | Martha | 7901-package-install-fix-resource-status-validation |
| pending | 2934-2954 | James | ja_20260501_loinc_loading |
| pending | 2931-2933 | James | ja_20260522_batch2_write_to_future_steps |
| pending | 2930 | Justin D. | GL-8717-r5-patch-encounter-npe |
| pending | 2929 | Yaling | 7897-fix-history-query-cache |
| pending | 2928 | Etienne | GH-7851-fix-subject-chained-sp-megascale | 
| pending | 2926-2927 | James | ja_20260428_terminology_write_operations | 
| merged | 2925 | Justin D. | jd-20260225-fix-sp-disabling |
| merged | 2924 | James | [ja_20260410_combo_with_dates](https://github.com/hapifhir/hapi-fhir/tree/ja_20260410_combo_with_dates) |
| pending | 2923 | leif | https://github.com/hapifhir/hapi-fhir/pull/7715 |
| pending | 2919-2922 | James | ja_20260410_combo_with_dates |
| merged | 2918 | LuisB | 77777-fix-auto-version-references-cross-partition-bypass |
| pending | 2915-2917 | jason | jr-20260415-error-handling |
| pending | 2912, 2913, 2914 | leif | handling-long-running-tasks |
| pending | 2910-2911 | Yaling | 7767_validate_resource_expression_for_SP_creation |
| pending | 2908-2909 | emre | ed_primary_patient_compartment_extension |
| pending | 2907 | jason | jr-20260407-recurse-dependencies |
| pending | 2901-2906 | james | ja_20260401_batch2_job_attachments |
| pending | 2898-2900 | james | ja_20260406_meta_ops_efficiency |
| pending | 2894-2897 | emre | ed_primary_patient_compartment_extension |
| pending | 2890-2893 | dotasek | do-20260331-org-hl7-fhir-core-6-9-4 |
| pending | 2888-2889 | James | ja_20260325_terminology_property_improvements |
| pending | 2887 | leif | handling-long-running-tasks |
| pending | 2885-2886 | James | ja_20260325_terminology_property_improvements |
| pending | 2883-2884 | James | ja_20260324_streamline_preexisting_unique_index_detection |
| pending | 2880-2882 | Emre | emre-merge-patient-id-mode-rebased |
| pending | 2876-79 | juan | 7649-add-_compartmentchange-search-parameter-to-find-patients-with-compartment-resource-changes-since-a-given-date |
| merged | 2875 | Justin D. | jd-20260225-fix-sp-disabling |
| pending | 2873-2874 | Juan | 7585-make-mdm-matchingsimilarity-algorithm-architecture-extensible-via-factory-registration |
| pending | 2872 | leif | 7609-npm-dry-run |
| pending | 2864-2871 | james | ja_20260120_pid_mode_resource_policies |
| pending | 2861-2863 | dotasek | do-20260302-org-hl7-fhir-core-8-6-2 |
| merged | 2856-2860 | Aditya | 7562-support-fhirpath-evaluation-in-cdshooksprefetchtemplate |
| pending | 2846-2855 | Juan | 7585-make-mdm-matchingsimilarity-algorithm-architecture-extensible-via-factory-registration |
| pending | 2845 | James | ja_20260217_partitioned_merge |
| pending | 2842-44 | Juan | https://github.com/hapifhir/hapi-fhir/pull/7554
| merged | 2841 | James | https://github.com/hapifhir/hapi-fhir/pull/7560 |
| pending | 2840 | James | ja_20260209_avoid_hapi_dupes |
| pending | 2839 | James | ja_20251209_megascale_pid_bulk_export |
| pending | 2838 | Emre | emre-generic-merge-2-rebased | 
| pending | 2837 | James | ja_20251209_megascale_pid_bulk_export |
| merged | 2835-2836 | Volodymyr | 7412-batch-reading-externally-stored-resource-during-search |
| pending | 2834 | Emre | emre-generic-merge-2-rebased | 
| pending | 2833 | MichaelB | https://github.com/hapifhir/hapi-fhir/pull/7165 |
| pending | 2831-2832 | JorisHeadease | https://github.com/hapifhir/hapi-fhir/pull/7425 |
| pending | 2830 | james | ja_20251204_refactor_reindex_to_bulk_modify_framework |
| pending | 2823-2829 | dotasek | do-20251128-use-core-6-7-7 |
| pending | 2822 | Yaling | 7384-MDM-expansion-on-chained-reference-search |
| pending | 2821 | Jason R | jr-20251124-improve-codeable-concept-merge |
| pending | 2820 | james | ja_20251106_megascale_bulk_terminology_update |
| pending | 2819 | patrick-werner | capture-sql-grammar-exceptions  |
| pending | 2818 | James | ja_20250922_add_remove_term_mappings |
| pending | 2817 | LuisB | 7210-consider-resource-whitelist-and-active-search-params-during-exports |
| pending | 2814-2816 | James | ja_20250904_add_delete_to_reindex_2 |
| pending | 2813 | Leif | 7208-validation-support-path |
| pending | 2809-2812 | Emre | emre-mdm-eid-match-only |
| pending | 2805-2808 | james | ja_20250902_fix_concept_translation_for_r5 |
| pending | 2803, 2804 | leif | 7227-additional-information-on-rts |
| pending | 2798-2802 | leif | 7208-update-search-param-registry |
| pending | 2796-2797 | dotasek | do-20250721-core-bump-6-6-0 |
| pending | 2792-2795 | Leif | 7208-update-search-param-registry |
| pending | 2789-2791 | James | ja_20250717_7114_auto_placeholder_concurrency |
| pending | 2788 | Emre | emre-fix-unknown-code-validation-errors |
| pending | 2787 | James | ja_20250717_7114_auto_placeholder_concurrency |
| merged | 2786    | Justin D.    | mergeback-1-rel-8-4 | 
| pending | 2759-2780 | mark | TBD |
| rejected | 2757-2758 | dotasek | do-20250721-core-bump-6-6-0 |
| pending | 2756 | james | ja_20250718_add_reindex_pointcut |
| merged | 2752-2754 | Michael | mb-add-kalm-filesystem-repository |
| merged | 2747-2751 | Emre | emre-undo-merge-rebased-2 | 
| pending | 2745-2746 | James | ja_20250717_7114_auto_placeholder_concurrency | 
| merged | 2741-2744 | Justin D. | 7002-supporting-reindex-of-deleted-resources |
| merged  | 2736-2740 | Michael | mb-in-memory-repository |
| pending | 2734-2735 | dotasek | do-20250630-core-bump-6-5-27 |
| pending | 2733 | Yaling | 7095-with-partitioning-a-create-with-update-overwrite-the-initial-resource |
| merged | 2728-2732 | Emre | emre-undo-replace-references-rebased |
| pending | 2727 | James | ja_20250909_6983_selective_fulltext |
| pending | 2725, 2726 | Leif | 7071-handle-invalid-fhirpath |
| pending | 2724 | Leif | 7040-contained-resources-plusplus |
| merged | 2723 | Emre | emre-merge-provenance |
| pending | 2722 | Ken | khs-20250603-header-standardization |
| pending | 2721 | James | fix-transaction-boundary-inside-reduction-step-process-chunk |
| pending | 2719-2720 |  Leif | 7001-allow-patching-for-primitives |
| pending | 2716,2717,2718 | Justin D. | jd-20250605-support-patch-history-rewrite |
| pending | 2710-2715 | Leif | 7001-allow-patching-for-primitives |
| pending | 2705-2709 | Juan | 6996-add-interceptor-to-support-message-severity-modification |
| pending | 2704 | Leif | 7001-allow-patching-for-primitives |
| pending | 2702-2703 | KenS | khs-20250508-mdm-publisher |
| pending | 2701 | PatrickW | fix/expunge-historical-version-exception-message |
| pending | 2648 - 2700 | Mark | tba |
| pending | 2647 | Ken | broker-api |
| pending | 2646 | Ibrahim | in-memory-valueset-filter-support |
| pending | 2645 | Emre | emre-partition-req-header |
| merged | 2644 | Luke | ld-20250421-npm-find-package-asset-throw-resource-not-found |
| pending | 2642-2643 | Emre | emre-partition-req-header |
| merged | 2637-2641 | Brenin | br-20250415-add-hapi-fhir-repository |
| pending | 2636  | Michael    | mb-synthea-patient-id-mode |
| pending | 2635  | Emre    | emre-cds-hooks-operation-outcome |
| pending | 2633-2634  | James    | ja_20250117_tokenization |
| pending | 2632 | Emre | emre-cds-hooks-enforce-fhir-server-tls |
| merged | 2631 | Volodymyr | 7412-batch-reading-externally-stored-resource-during-search |
| pending | 2620-2630 | Juan | 6591-share-camel-infrastructure-so-routes-can-be-created-within-modules |
| merged| 2618-2619 | James | krauzer:6302-upgrade-jena |
| merged| 2617 | Emre | emre-fhir-patch-replace-fix-3 |
| pending | 2616 | James | ja_20250108_catch_wrong_resource_type |
| pending | 2605-2615 | Ken | khs-20241228-migration-columns |
| pending | 2605-2614 | Juan | 6591-share-camel-infrastructure-so-routes-can-be-created-within-modules |
| pending | 2598-2604 | James | ja_20240718_pk_schema_selector |
| merged | 2597 | Ken | 6486-implement-patient-merge |
| pending | 2596 | Leif | 6574-store-raw-json-when-parsing |
| merged | 2594-2595| Emre | 6486-implement-patient-merge |
| pending | 2591-2593 | James | update_spring_boot |
| pending | 2582-2590 | Juan | 6545-add-rehoming-operation |
| merged | 2575-2581 | Ibrahim | introduce-apache-httpclient5 |
| pending | 2574 | Ken | 6837-mdm-rules-mode |
| pending | 2568-2573 | James | ja_20240718_pk_schema_selector |
| pending | 2567 | Justin Dar | jd-20241030-fix-fulltext-searches-with-accurate-total-2 |
| pending | 2562-2566 | James | ja_20240718_pk_schema_selector | ja_20240718_pk_schema_selector |
| merged | 2554-2559(inclusive),2561 | Luke | 6560-evaluate-measure-timezone | ld-20240919-evaluate-measure-timezone |
| pending | 2552,2553 | leif | 6285-value-set-expansion-issues |
| merged | 2548-2551 | ad1306 | 6513-cds-hooks-returns-400-when-extension-passed-in-the-request |
| merged | 2547 | Ibrahim | fix-xa-suspend-errors |
| pending | 2545-2546 | etienne poirier | 6203-subscriptionvalidatinginterceptor-allows-invalid-url-for-rest-hook-endpoint |
| pending | 2543-2544 | kevindougan | 6173-log-unhandled-exceptions |
| merged | 2542 | jp | feature-6140-common-api |
| pending | 2539-2541 | james | ja_20240604_allow_disable_param |
| merged | 2536-2538 | ad1306 | 6023-cds-hooks-allow-arbitrary-strings-for-extensions |
| pending | 2535 | tadgh | https://github.com/hapifhir/hapi-fhir/issues/6046 |
| pending | 2534 | jkiddo | https://github.com/hapifhir/hapi-fhir/pull/5975 |
| merged | 2529-2533 | Luke | ld-20240530-search-url-with-partition-id-keep-existing-table |
| pending | 2528 | jamesagnew | ja_20240616_detect_duplicate_codes |
| pending | 2527 | leif | 5986-deserialization-of-iresourcepersistenceid |
| pending | 2526 | leif | 5968-value-set-expansion-filtered-by-url |
| merged | 2525 | Volodymyr | 5937-reduce-storage-required-for-indexing-tables |
| merged | 2523,2524 | Luke | ld-20240523-lucene-chain-sort-silently-not-working |
| merged | 2522 | Volodymyr | 5937-reduce-storage-required-for-indexing-tables |
| pending | 2521 | Leif | batch2-workchunk-states-hapi |
| pending | 2513-2520 | Etienne | postgres-migrate-from-lob-datatype |
| cancelled| 2510-2512 | Martha | mm-20240408-introduce-container-ord-seach-parameter-and-populate |
| pending | 2508-2509 | dotasek | do-20240311-core-bump-6-3-2 |
| pending | 2507 | Leif | 5745-ready-state-batch2 |
| pending | 2505-2506 | Juan | 5410-create-smile-processor-to-read-write-a-message-from-to-a-smile-managed-topic |
| pending | 2504 | Nathan Doef | nd-2024-02-02-posting-transaction-bundles-with-collection-bundles |
| pending | 2501-2503 | Juan | 5410-create-smile-processor-to-read-write-a-message-from-to-a-smile-managed-topic |
| pending | 2499-2500 | James | ja_20240213_5110_fix_tx |
| merged | 2498 | Luke | ld-20240209-search-by-identifier-inconsistent-results |
| pending | 2497 | Tadgh | trifork:feature/chained-location |
| merged | 2496 | Luke | ld-20240206-fhir-delete-5-000-resource-lock-spix-limit-res-ids |
| merged | 2495 | Martha | mm-20240205-non-chained-reference-search-ignores-resource-type-in-reference |
| pending | 2494 | james | ja_20240111_ips_allow_external_fetch |
| pending | 2488-2493 | dotasek | do-20240202-core-bump-6-2-16
| pending | 2487 | Gary | https://github.com/hapifhir/hapi-fhir/pull/5655 | 
| pending | 2486 | Juan | 5632-bulk-export-response-must-have-required-fields-when-no-resources-matched | 
| pending | 2483-2485 | Juan | 5410-create-smile-processor-to-read-write-a-message-from-to-a-smile-managed-topic |
| cancelled | 2480-2482 | Martha | mm-20240117-support-basic-mimetypes-codesystem |
| pending | 2478-2479 | Juan | jm-hibernate-sql-log-filter |
| merged | 2475-2477 | Juan | jm-disallow-resource-updates-cross-patient-compartment |
| pending | 2456-2473 | dotasek | do-20231213-core-bump-6-2-6 |
| merged | 2455,2474 | Luke | ld-20231213-postgres-collation-utf8-migration-detect-add-index |
| merged | 2450-2454 | Martha | mm-20231129-remote-terminology-lookup-code-system-designation-language-null |
| merged | 2448-2449 | Luke | ld-20231204-sql-column-optional-lowercase |
| merged | 2447 | Luke | ld-20231123-base-client-client-response-pointcut-mutate-response |
| pending | 2445-2446 | Dušan | feature_5462 |
| pending | 2444 | Taha | issue-5442-fetch-ignores-canonical-urls |
| pending | 2443 | Michael | 5395-search-cleaner-faster |
| merged | 2441-2442 | Juan | 4706-hybrid-provider-endpoint-available-as-camel-endpoint |
| merged | 2434-2440 | Brenin Rhodes | br-20230720-add-cds-on-fhir |
| pending | 2432-2433 | James | ja_20230911_lanugage_sp |
| merged | 2431 | Steven | 5246-bulk-export-merge-steps | 
| merged | 2430 | dotasek | do-20230821-core-bump-6-0-25 | 
| pending | 2429 | James | ja_20230817_improve_hfql_error_msgs | 
| merged| 2427-2428 | Justin Dar | 5037-goldenresource-remains-when-target-resource-deleted |
| merged | 2426 | Juan | jm-gateway-route-matcher-consider-operation |
| pending | 2424 | Leif | 5141-all-updated-resources-to-link-to-existing-resources |
| merged | 2422-2423, 2425 | Luke | ld-20230728-delete-expunge-over-10k-resources-deletes-only-10k |
| pending | 2421 | Ken Stevens | mdm loader |
| pending | 2420 | Steve Corbett | sc-20230724-urlbased-tenant-strategy-change |
| merged | 2417-2419 | Volodymyr Korzh | 5094-_source-search-parameter-needs-to-support-modifiers |
| pending | 2416 | james | ja_20230607_fql |
| pending | 2415 | Tyner Guo | 5112-unable-to-expunge-deleted-codesystem-until-several-minutes-later |
| pending | 2394-2414 | james | ja_20230607_fql |
| pending | 2372-2393 | ken | cds-hooks |
| merged | 2370-2371 | dotasek | do-20230626-core-6-0-16 |
| pending | 2369 | james | ja_20230628_bulk_export_security |
| merged | 2368 | juan | issue-5004-make-bundleutil-also-accept-name-prev-for-previous-links |
| merged | 2367 | tadgh | 5030- |
| merged | 2366 | Lalith | 5011-partitioning-can-create-more-than-one-partition-with-same-id |
| pending | 2363-2365 | James | ja_20230617_encode_non_resource |
| merged | 2362 | Justin Dar | 4968-MDM-throws-nonsensical-error-when-updating-resources-after-mdm-clear |
| merged | 2353-2360 | juan | 2351-smile-3012-fresenius-add-fhir-gateway-cache-pagination-support |
| merged | 2352 | Volodymyr Korzh | 4957-validate-code-on-remote-terminology-service-returns-nullpointerexception |
| merged | 2350-2351 | David Otasek | do-20230526-core-bump-6-0-8 |
| pending | 2349 | james | ja_20230505_ |
| pending | 2348 | ken | ks-20230517-sub-dispatch |
| merged | 2347 | Volodymyr Korzh | 4888-draft-composite-searchparameter-creation-drops-component-definition-property |
| pending | 2346 | Leif Stawnyczy | 4891-bulk-export-do-not-recurse-unasked-for-resources |
| merged | 2345 | Juan | 4607-binary-access-write-doesnt-trigger-storage-binary-assign-blob-id-prefix-pointcut |
| pending | 2344 | ken | ks-20230504-pointcut-exceptions |
| pending | 2342-2343 | tadgh | fix-tag-work-on-master |
| pending | 2341 | tadgh | bulk-export-identifier-param-master |
| pending | 2336-2340 | Ken | ks-20230414-subtopic |
| pending | 2334-2335 | Etienne Poirier | 4504-a-resource-submitted-to-the-subscription... |
| pending | 2333-2333 | James | ja_20230409_bump_core |
| pending | 2331-2332 | Ken | ks-20230407-r4b-subs |
| pending | 2328-2330 | James | ja_20230409_bump_core |
| pending | 2322-2327 | Ken | ks-20230407-r4b-subs |
| merged | 2316-2321 | Brenin Rhodes | br-add-cr-operations |
| merged | 2311-2315 | Brenin Rhodes | feature-repository-api |
| merged | 2310 | Steven Li | 4693-enable-partitioning-in-bulk-import |
| pending | 2306-2309 | James Agnew | ja_20230325_location_near_sort |
| pending | 2305 | Nathan Doef | nd-20230322-nonexistant-sp |
| pending | 2304 | Ian Marshall | 4610-enable-partitioning-in-bulk-export |
| pending | 2303 | Etienne Poirier | 4504-resource-submitted-pipeline-is-lost-when-pipeline-encounters-an-issue |
| merged | 2306 | Luke | ld-20230530-mdm-bundle-identifier-matching-rule-mdm-clear-null-source-resource |


HAPI-FHIR uses an error tracking strategy where a unique code value is associated with a particular line of code that throws an error. The number increments as new lines of errors are added.

## Process
If you're adding new lines of code that throws errors and uses `Msg.code`, please update this table with a new row containing the latest code value you have used up to, your name, status of the MR, and the branch it's in.