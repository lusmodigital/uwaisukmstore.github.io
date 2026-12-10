# Indexability Audit

- Site: `local`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 6 |
| WORTHY | 0 |
| FIX-FIRST | 0 |
| NOT-INDEXABLE | 6 |
| Hard failures | 6 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 60 | NOT-INDEXABLE | robots_meta, canonical, sitemap, word_count, meta_description, structured_data |
| `/2017/03/` | 56 | NOT-INDEXABLE | robots_meta, canonical, sitemap, word_count, title, meta_description, structured_data |
| `/2017/03/09/hello-world/` | 66 | NOT-INDEXABLE | robots_meta, sitemap, word_count, title, meta_description, structured_data |
| `/author/admin/` | 56 | NOT-INDEXABLE | robots_meta, canonical, sitemap, word_count, title, meta_description, structured_data |
| `/category/uncategorized/` | 56 | NOT-INDEXABLE | robots_meta, canonical, sitemap, word_count, title, meta_description, structured_data |
| `/google4fd47cb72b3cc94a` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
