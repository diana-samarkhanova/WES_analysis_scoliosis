# Paired recalibration table checks

GATK BaseRecalibrator 4.7.0.0 completed two technical runs using the same GRCh38 reference and known-sites resources. The runs compared pooled and separate duplicate marking.

The review reconciled all seven read filters, both read groups and the observation totals in each table. SHA-256 checks matched before and after processing for the alignment files and their indexes. A monotonic counter confirmed event order. Wall-clock duration remains unverified.

Both tables passed the technical checks. No base qualities were changed and no processing mode was selected.
