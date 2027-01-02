## Phase 1: Data

### Q: How did you check for duplicate texts?
- **Problem:** Duplicate texts can leak from the training set into the validation set.
- **What I did:** First, I checked the training set for exact duplicates. Then I normalized the texts by lowercasing them and removing punctuation and extra spaces, and checked again.
- **Result:** 0 duplicates before normalization, 10 duplicated texts after.
- **Why it matters:** Exact matching is not enough to find duplicates.
