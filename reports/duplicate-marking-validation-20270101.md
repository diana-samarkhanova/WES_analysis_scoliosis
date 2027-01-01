# Duplicate marking validation

A synthetic control passed before processing. GATK MarkDuplicates 4.7.0.0 marked duplicates without removing reads. The workflow compared pooled and separate processing of two technical read groups.

All 47 scheduled commands returned success. The review reconciled duplicate totals, alignment counts, index summaries and checksums with the duplicate flag masked. SAMtools 1.25 provided the alignment checks.

The totals differ between the two processing modes. They do not identify which records changed flags or establish how libraries were prepared. The review used monotonic event order. Wall-clock duration remains unverified.
