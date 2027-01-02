# Paired recalibration and coding-depth checks

Both duplicate-marking strategies passed the technical checks. GATK ApplyBQSR 4.7.0.0 used the corresponding recalibration table for each strategy. Restoring original quality scores reproduced the recorded checksums for the fields tested in both workflows.

The paired depth comparison used the same 32,028,717 coding positions across 22 autosomes, including positions with zero depth. The workflow used samtools 1.25 and the union of MANE Select coding intervals from GENCODE 50 on GRCh38. Counts reconciled at seven thresholds from 1× through 200×.

These are two processing strategies for the same input. The coding intervals do not establish the capture design. No strategy was selected. Event order was verified with a monotonic counter. Wall-clock duration remains unverified.
