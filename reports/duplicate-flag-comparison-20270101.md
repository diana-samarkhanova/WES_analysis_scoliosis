# Record-level duplicate flag comparison

The read-only comparison completed all 16 phases. SHA-256 checks matched for three alignment files and their indexes before and after the comparison. The reference digest was also verified.

The comparison matched primary mapped records by read group and alignment fields through base qualities, masking only the duplicate bit. Other auxiliary fields were outside the comparison. All matches were unambiguous under this definition.

Every observed change was an additional duplicate flag under pooled marking. This result does not identify the original library preparation. No reads were removed and no processing mode was selected. Event order was verified using a monotonic counter.
