# strsim: design

## Model
- **Comparer:** scores how similar two strings are, from 0.0 (nothing in common) to 1.0 (identical). Every comparer scores equal strings 1.0, strings with no characters in common 0.0, and a near-match no lower than a mostly different pair. The metrics:
  - exact match (`StringCompare`): 1.0 or 0.0;
  - common trigrams (`CommonTrigrams`): shared trigrams over the union of both strings' trigrams; strings shorter than three characters score as an exact match;
  - edit distance (`Levenshein`): Wagner-Fischer with substitution costing two, normalised by the combined length;
  - Jaro-Winkler (`JaroWinkler`), boost threshold 0.7, prefix length 4;
  - longest common substring (`LCS`), over the combined length less the shared run.
- **Case-insensitive comparer:** wraps any comparer so it scores the lower-cased strings (`WrapNoCase`).
- **List similarity:** the best score any comparer gives over all pairs drawn from two lists of names (`ListSimilarity`), for matching an artist or group under its alternative names.

TODO(user): `Levenshein` is misspelt in the exported name. Renaming it breaks callers; decide whether to rename it (with a deprecated alias) or keep it.

TODO(user): `TestRealWorld` prints which metric scores the sample album and artist pairs best but asserts nothing. Decide whether it is a spec (and what it asserts) or a benchmark to move out of the tests.

## Tests
- Pending mark: `pending(t)`, called first in a model-level test, skips it unless `RUN_PENDING=1` is set; defined in `pending_test.go`.
- Model-level tests are in `strsim_test.go` (package `strsim_test`), run with `go test ./...`. Unit tests below the comparers go in `*_unit_test.go`.
