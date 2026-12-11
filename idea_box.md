# ideas for accelerating `conflict`
ep, 2026-12-11

- screen_reviewers() checks every author × reviewer combination. try parallelizing or batching the requests, eg with httr2::req_perform_parallel(), curl::multi_run(), or the future/furrr packages.
- reduced nb requests. Instead of querying per pair, fetch each person's works once (OpenAlex supports filtering by author ID and OR-ing up to 100 IDs in one filter), cache them, and do the pairwise comparison locally. eg try `memoise` (had pbs with that in initial trials)
- JSON parsing. If the OpenAlex responses are large and you parse them with jsonlite, that could be a minor cost. Switching to yyjsonr or RcppSimdJson ?
