# Independent alignment checks

Two input groups completed separate alignment, coordinate sorting and indexing with BWA-MEM 0.7.19 and samtools 1.25.

- Paired-input integrity checks passed for both groups.
- Primary record fingerprints matched in every comparison bucket.
- Saved command receipts and index counts agreed with the full stream checks.
- Wall-clock durations remain excluded because the timing sources disagreed.

The next step is to verify the retained file digests before merging. No merged output is counted at this checkpoint.
