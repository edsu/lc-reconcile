# Benchmarks

`bench/` holds a benchmark made from LC's own cataloguing.
`bench/headings.jsonl` is 4,154 contributor, subject and genre/form
headings from 680 LC BIBFRAME records, sampled across all 346,991 records
in `bluecore-models/uploads/batch_*.tar.gz`. Each has the label and
classes the description gives it (`Person`, `Topic` and `ComplexSubject`,
...), the marcKey if it has one, and the authority LC linked it to, if LC
did. A label and a class are all a heading described as BIBFRAME has; a
marcKey is left over from converting MARC, and 3,386 of these have one.
The 1,137 headings LC didn't link are kept too, with no answer: subjects
with subdivisions LC never established as one heading, mostly, and they
are the ones that fall through to the similar-heading search.
`bench/extract.py` makes the sample from the records:

```
uv run python bench/extract.py ../bluecore-models/uploads/batch_*.tar.gz
```

To time every lookup in the sample, one at a time and in-process, and
compare the answers and timings before and after a change:

```
uv run python bench/lookups.py run before      # by label and type
uv run python bench/lookups.py run before-mk --by marcKey
# ... change something ...
uv run python bench/lookups.py run after
uv run python bench/lookups.py compare before after
```

A run is kept in `bench/runs/NAME.jsonl`, which isn't checked in, and
prints its timings by how each heading was found and its accuracy against
LC's links. `compare` prints two runs side by side, and every heading whose
candidates changed, with what LC linked it to. On 2026-10-22, on the
machine below, by label and type:

| Found | Headings | Median | 90th percentile | 99th percentile | Slowest | Total |
|---|---|---|---|---|---|---|
| an exact heading, earlier form or variant | 3,411 | 0.5 ms | 0.9 ms | 3 ms | 7 ms | 1.8 s |
| only similar headings | 682 | 226 ms | 1.7 s | 3.4 s | 22 s | 382 s |
| nothing | 61 | 181 ms | 2.9 s | 12 s | 19 s | 74 s |

The 18% of headings that fall through to the similar-heading search take
99.6% of the time. The slowest are genre/forms (`Translations into
English`, 22 s; `Executive department publications`, 10-19 s) and long
subdivided subjects. By marcKey, the 3,386 headings that have one take
80 s in all, since a marcKey finds more of them exactly. Of the 2,906
headings LC linked to an authority, both ways give LC's own choice for
2,815 (96.9%) and never another heading. The 20 missed, and the 61 given
their LCSH twin, are all children's headings: a query reaches LC's
children's subjects only by asking for that scheme, and these don't.

`bench/bench.py` measures accuracy and HTTP latency and throughput against
the service:

```
uv run --extra server lc-reconcile serve --port 8000
uv run python bench/bench.py --url http://127.0.0.1:8000
```

The figures below are from 2026-10-22, on an Apple M3 Pro (12 cores,
36 GB) with every scheme in a 9.6 GB index, and Python 3.13, with the
service's default of 12 workers. Each pass ran once untimed first, so the
index was in the page cache; the first lookups in a cold file take far
longer. The clients ran on the same machine.

**Accuracy.** Of the 2,906 headings LC linked to an authority:

| Outcome | By label and type | By marcKey |
|---|---|---|
| `match: true` for LC's own choice | 2,815 (96.9%) | 2,815 (96.9%) |
| `match: true` for another heading | 0 | 0 |
| `match: true` for the LCSH twin of a children's heading | 61 (2.1%) | 61 (2.1%) |
| LC's choice the first candidate | 9 (0.3%) | 9 (0.3%) |
| LC's choice another candidate | 1 | 1 |
| missed | 20 (0.7%) | 20 (0.7%) |

The children's headings (Cats, Bears, Animal infancy) are a limit of the
query, not of matching. A label query reaches LC's children's subjects
only by asking for that scheme, and these don't; and LC's BIBFRAME gives
a subject's authority marcKey (`150  $aCats`), which has lost the second
indicator of the bibliographic `650 _1` that says it's a children's
heading. Of the 1,137 headings LC didn't link, queried by label and type,
491 match a heading exactly -- names, jurisdictions, subdivided subjects
and genre/forms that are headings in the index although the description
doesn't link them -- 592 get only candidates, and 54 nothing.

**One request at a time**, over HTTP:

| Request | Requests | Median | 95th percentile | 99th percentile |
|---|---|---|---|---|
| reconcile one label + type | 4,154 | 0.9 ms | 462 ms | 2.0 s |
| reconcile one marcKey | 3,386 | 1.0 ms | 7 ms | 613 ms |
| reconcile a label LC didn't link | 1,248 | 22 ms | 1.8 s | 3.0 s |
| reconcile a batch of 50 marcKeys | 68 | 404 ms | 3.9 s | 4.6 s |
| suggest, 6-character prefix | 4,073 | 13 ms | 142 ms | 196 ms |
| preview | 2,906 | 0.4 ms | 0.8 ms | 1.0 ms |

In-process, through the library, the figures are much the same: HTTP adds
about half a millisecond. Exact lookups take about a millisecond. A query
that finds nothing exact falls through to the similar-heading search and
takes from tens of milliseconds to seconds, when its words are common and
its type is rare, or when no label has all its words and the search for
any of them matches millions of labels. By label and type that is about
one query in six, and by marcKey, which finds more exactly, one in
seventeen. A batch waits for its slowest query.

**In parallel**, single marcKey queries and suggest requests per second,
by `serve --workers`:

| Workers | Reconcile, 8 clients | Reconcile, 32 clients | 99th percentile, 32 clients | Suggest, 16 clients |
|---|---|---|---|---|
| 1 | 76 | 69 | 12.0 s | 17 |
| 4 | 185 | 193 | 4.0 s | 195 |
| 8 | 243 | 255 | 3.1 s | 248 |
| 12 | 245 | 240 | 2.9 s | 290 |

One process does its matching on one core, so beyond about four clients it
only queues them. Worker processes share the index file and the page cache,
and gain little past eight on this machine.

