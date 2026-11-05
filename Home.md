# VivaceGraph

VivaceGraph is an open source graph database written in pure Common Lisp.
It takes design inspiration from CouchDB, neo4j and AllegroGraph. Graphs are
stored as CLOS objects in memory-mapped files, with no external storage
engine. Writes are ACID transactions. You query with Lisp functions or with
an embedded Prolog.

**Current release: [4.1.0](https://github.com/kraison/vivace-graph/releases/tag/v4.1.0)
(2026-10-31).** This page describes that release. The full record of
changes is in [`CHANGELOG.md`](https://github.com/kraison/vivace-graph/blob/v4.1.0/CHANGELOG.md).

Using VivaceGraph, or thinking about it? Please say hello in
[Discussions](https://github.com/kraison/vivace-graph/discussions/459).
Questions, ideas and reports of what you use it for are all welcome there.
Bugs go in [Issues](https://github.com/kraison/vivace-graph/issues).

## What it does

Chapter numbers refer to the
[developer's manual](https://github.com/kraison/vivace-graph/blob/v4.1.0/docs/vivace-graph-v3-doc.org).

- **An object graph with a schema.** You define vertex and edge types with
  `def-vertex` and `def-edge`, with typed slots and inheritance. Types can
  also be created at runtime from data, and they survive a restart.
  Constraints include domain and range, cardinality, disjointness, and
  write-once or named value constraints on slots. (Chapters 4, 8 and 17)
- **ACID transactions.** Every write runs inside `with-transaction`. Since
  4.1.0 a read inside a transaction sees that transaction's own writes.
  Views are the exception: they update at commit. (Chapter 5)
- **Versioned nodes (MVCC).** An update keeps the previous version, under a
  retention policy you configure. Reads can run against a consistent
  snapshot. `with-as-of` reads the graph as it was at an earlier epoch.
  (Chapter 12, [`docs/time-travel.md`](https://github.com/kraison/vivace-graph/blob/v4.1.0/docs/time-travel.md))
- **Queries in Prolog or Lisp.** `select` runs a Prolog query with
  `findall`, `catch`/`throw`, control flow, and per-query limits on time and
  inferences. You can write your own functors. In Lisp, there are
  `map-vertices`, `map-edges`, `traverse` and `outgoing-edges`.
  (Chapters 6 and 7)
- **Indexes.** Map and map-reduce views; ordered indexes on a slot's value
  (`def-index`); unique constraints (`:unique`); and vector indexes with
  cosine nearest-neighbour search (`vector-search`). (Chapter 8)
- **Spatial queries.** A geometry slot gets its own geohash-backed index.
  Queries find nodes near a point, the nearest k, or within or
  intersecting an area. They work from Lisp or Prolog. An optional GEOS
  binding adds exact topology. (Chapter 13)
- **Graph algorithms** (optional). Shortest paths (Dijkstra, A\*),
  PageRank and HITS, connected components, max-flow, random-graph
  generators, and GML, Pajek and Graphviz I/O. The streaming algorithms
  are also Prolog predicates. (Chapter 14)
- **Replication.** Master/slave replication gives redundancy and
  horizontal read scaling. Peer replication is hub-and-spoke for
  offline-first devices: each device syncs only the part of the graph it
  is allowed to see, and can author while disconnected. (Chapters 10
  and 16)
- **Backends and stores.** An in-memory backend keeps the whole graph as
  live Lisp objects. Several graphs can be open in one image under a
  defined contract. Backup, transaction-log replay and recovery are built
  in. (Chapters 3, 11, 15 and 17)
- **Temporal claims and rules** (optional). `graph-db/spacetime` records
  claims with validity extents and provenance. `graph-db/rules` reads
  claims as Prolog facts and runs rules, recursive ones included, as
  versioned producers. (Chapter 18,
  [`docs/rules.md`](https://github.com/kraison/vivace-graph/blob/v4.1.0/docs/rules.md))
- **Serving it.** A REST API (Chapter 9), and a web cockpit
  (`graph-db/gui`) with a neighbourhood explorer and a query workbench.
  `graph-db/query` runs query text you didn't write under guards, with
  paging, and needs no web stack
  ([`docs/guarded-query.md`](https://github.com/kraison/vivace-graph/blob/v4.1.0/docs/guarded-query.md)).

## Supported Lisps

| Implementation | Status |
| --- | --- |
| SBCL >= 1.045 | Supported; macOS arm64 and Linux x86_64 |
| ECL >= 26.5.5 | Supported; macOS arm64 and Linux x86_64. Earlier ECL releases are not |
| Clozure CL | Linux x86_64 only. There is no usable CCL on Apple-silicon Macs |
| LispWorks | Untested. The code is conditionalized for it, but no one has run it on a current release |

## Installing

VivaceGraph is not in the Quicklisp dist. Clone it into your
`local-projects` directory, and Quicklisp fetches everything else:

```bash
cd ~/quicklisp/local-projects
git clone https://github.com/kraison/vivace-graph.git
```

Each release is merged into `master` and tagged. To get exactly this
one, add `--branch v4.1.0`. Then load it:

```lisp
(ql:quickload :graph-db)
```

If Quicklisp doesn't find it, run `(ql:register-local-projects)` once.

`graph-db/spacetime` and `graph-db/rules` also need
[`cl-temporal-extent`](https://github.com/kraison/cl-temporal-extent)
0.3.0 or later, which isn't in Quicklisp either. Clone it beside
vivace-graph in the same way.

## Quick start

This runs as it stands on 4.1.0, in a fresh image with SBCL's default
heap. It writes under `/var/tmp/vg-demo/`.

```lisp
(ql:quickload :graph-db)

(defpackage :vg-demo (:use :cl :graph-db))
(in-package :vg-demo)

;; Every store needs a system directory: it holds the registry that
;; assigns type ids to every graph the image opens.
(setf *system-directory*
      (namestring
       (ensure-directories-exist "/var/tmp/vg-demo/system/")))

;;; Schema.  Load it before MAKE-GRAPH or OPEN-GRAPH.
(def-vertex person ()
  ((name :type string)
   (email :type string :unique t))
  :demo)

(def-vertex product ()
  ((name :type string)
   (upc :type string))
  :demo)

(def-edge likes () () :demo)

(setq *graph* (make-graph :demo "/var/tmp/vg-demo/graph/"))

;;; Indexes: one on a slot's value, and a map-reduce view.
(def-index product upc :demo)

(def-view popularity :greaterp (likes :demo)
  (:map (lambda (edge) (yield (string-id (to edge)) 1)))
  (:reduce (lambda (keys values)
             (declare (ignore keys))
             (apply '+ values))))

;;; Every write happens inside a transaction.
(with-transaction ()
  (let ((ann (make-person :name "Ann" :email "ann@example.com"))
        (bob (make-person :name "Bob" :email "bob@example.com"))
        (tea (make-product :name "Tea" :upc "0001"))
        (jam (make-product :name "Jam" :upc "0002")))
    (make-likes :from ann :to tea :weight 2.0)
    (make-likes :from bob :to tea :weight 1.0)
    (make-likes :from bob :to jam :weight 5.0)))

;;; Reads
(unique-lookup *graph* 'person 'email "ann@example.com")
(index-lookup *graph* 'product 'upc "0002")

;; Prolog: who likes what?
(select (:flat nil) (?who ?what)
  (likes ?p ?t)
  (node-slot-value ?p name ?who)
  (node-slot-value ?t name ?what))
;; => (("Ann" "Tea") ("Bob" "Tea") ("Bob" "Jam"))

;; The view: how many likes each product has.
(map-reduced-view (lambda (key id count)
                    (declare (ignore id))
                    (list (name (lookup-vertex key)) count))
                  'likes 'popularity :collect-p t)
;; => (("Tea" 2) ("Jam" 1)), in the order of the products' ids

;;; Updating: copy the node, change the copy, save it.
(defvar *before* (latest-epoch *graph*))

(with-transaction ()
  (let ((ann (copy (unique-lookup *graph* 'person 'email
                                  "ann@example.com"))))
    (setf (email ann) "ann@example.org")
    (save ann)))

;; Every node is versioned: read the graph as it was.
(with-as-of ((*graph*) *before*)
  (select-flat (?e)
    (is-a ?p person)
    (node-slot-value ?p name "Ann")
    (node-slot-value ?p email ?e)))
;; => ("ann@example.com")

(close-graph *graph*)
```

Things worth knowing from the start:

- **`make-graph` creates a store, and refuses one that already exists.**
  To come back to this graph in a later session, load the same schema,
  set `*system-directory*`, and call
  `(open-graph :demo "/var/tmp/vg-demo/graph/")`. To run the example
  again from scratch, delete `/var/tmp/vg-demo/`.
- **Load the schema before opening a graph.** The store records type
  metadata but not the classes, so the `def-vertex` and `def-edge` forms
  must already be loaded.
- **Copy before you modify.** A lookup returns the shared cached node.
  Change a `copy` inside a transaction and `save` it. Writing to the
  cached node signals an error. A node created in the same transaction
  needs no copy.
- **Always `close-graph`.** A graph that was not closed cleanly is
  refused at the next open until it is recovered (Chapter 11).

For more, see
[`examples/example.lisp`](https://github.com/kraison/vivace-graph/blob/v4.1.0/examples/example.lisp).
It is the full walkthrough: views, ordered, unique and vector indexes,
transactions, Prolog and spatial queries.
[`examples/example-spacetime.lisp`](https://github.com/kraison/vivace-graph/blob/v4.1.0/examples/example-spacetime.lisp)
does the same for temporal claims.

## Systems

`graph-db` loads the engine, replication, the REST API and the guarded
query runner. The others load on their own:

| System | What it adds | Needs |
| --- | --- | --- |
| `graph-db/core` | The engine alone, with no HTTP server and no network replication. Meant for embedding, and cross-compiles under ECL | |
| `graph-db/query` | The guarded query runner (loaded by `graph-db`) | |
| `graph-db/algorithms` | Graph algorithms | |
| `graph-db/algorithms-io` | GML and Pajek import, Graphviz export | |
| `graph-db/gui` | The web cockpit | |
| `graph-db/spacetime` | Claims with temporal extents and provenance | `cl-temporal-extent` >= 0.3.0 |
| `graph-db/rules` | Claims as Prolog facts, and rules as producers | `cl-temporal-extent` >= 0.3.0 |
| `graph-db/geos` | Exact spatial topology and validity repair | the `libgeos_c` C library |

## Documentation

- [The developer's manual](https://github.com/kraison/vivace-graph/blob/v4.1.0/docs/vivace-graph-v3-doc.org),
  in 19 chapters with an API reference. It covers the storage engine, the
  object model, transactions, Prolog, indexing, REST, replication,
  backup, MVCC, spatial queries, algorithms, the in-memory backend, peer
  replication, multiple graphs, temporal claims and performance
  measurement. Gwang-Jin Kim
  ([@gwangjinkim](https://github.com/gwangjinkim)) wrote it, the
  project's first thorough documentation. It is maintained alongside the
  code.
- [`README.md`](https://github.com/kraison/vivace-graph/blob/v4.1.0/README.md)
  has an announcement for each release, including what broke and how to
  migrate.
- [`docs/`](https://github.com/kraison/vivace-graph/tree/v4.1.0/docs)
  holds the design documents behind each subsystem.

## Upgrading

- **From 4.0.x:** 4.1.0 opens 4.0.x stores as they are. There is no
  on-disk format change and no peer-protocol bump.
- **From anything before 4.0.0:** 4.0.0 changed the on-disk format, and
  `open-graph` refuses an older store with an error that points at
  `migrate-graph`. That function copies the graph into the current
  format in one call, by snapshot and replay. See "Migrating an older
  graph to v3" in Chapter 12.
- **Code written for an older release:** each release announcement in
  the README lists its API changes. The ones most likely to bite:
  a store needs a `*system-directory*` (4.0.0), and every spatial query
  takes a scope as its first argument (3.0.0).

## Running the tests

The tests are FiveAM suites run through ASDF. A full run needs a larger
heap than SBCL's default:

```bash
sbcl --dynamic-space-size 12288 --non-interactive \
  --eval '(asdf:test-system :graph-db)'
```

The other suites are `graph-db/concurrency-test`, `graph-db/acid-test`,
`graph-db/stress-test`, `graph-db/concurrent-stress-test`,
`graph-db/spacetime-test`, `graph-db/query-test`, `graph-db/rules-test`,
`graph-db/algorithms-test`, `graph-db/gui-test` and `graph-db/geos-test`.
To run a single FiveAM suite of the main tests in a fresh image, use
`tests/run-suite.sh`, as in `tests/run-suite.sh geohash-suite`. Don't
call `fiveam:run!` directly: ASDF's test operation sets up the fixtures
it needs.
[`tests/README.md`](https://github.com/kraison/vivace-graph/blob/v4.1.0/tests/README.md)
has the details.

## Contributing

Development happens on the `experiment` branch, and pull requests go
there. `master` moves only when tested work is promoted to it, as every
release is. CI runs the tests on every pull request, and the full suite
on every push to `experiment`.

[`docs/codebase-notes.md`](https://github.com/kraison/vivace-graph/blob/v4.1.0/docs/codebase-notes.md)
is the short guide to writing code here: the core idioms, the efficient
way to do common things, and the traps.

## History

This is the third ground-up design of VivaceGraph. The repository was
called `vivace-graph-v3` until July 2026. GitHub redirects the old URLs,
and the ASDF system is still `graph-db`. VivaceGraph is released under
the MIT license.
