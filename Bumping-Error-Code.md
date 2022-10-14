# Bumping Error Code Value in HAPI FHIR

## Active changes
| status | code value | dev name | hapi branch |
|--------|---------|----------|-------------|
| merged | 2141 | Steven Li | 4030-bulk-export-to-support-fhir-basepatientid$export-endpoint |
| pending | 2144 | Ken | khs-20220927-mutator-remove |
| pending | 2145 | JA | ja_20220926_sharded_db |
| pending | 2146 | Samuel Lee | 4133-extend-$member-match-to-validate-matched-patient |
| pending | 2147 | Samuel Lee | 4133-extend-$member-match-to-validate-matched-patient |
| pending | 2148 | Samuel Lee | 4133-extend-$member-match-to-validate-matched-patient |

HAPI-FHIR uses an error tracking strategy where a unique code value is associated with a particular line of code that throws an error. The number increments as new lines of errors are added.

## Process
If you're adding new lines of code that throws errors and uses `Msg.code`, please update this table in a new column with the latest code value you have used up to, your name, status of the MR, and the branch it's in.