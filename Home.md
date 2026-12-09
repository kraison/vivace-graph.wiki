# VivaceGraph

Most databases store facts and leave the reasoning to your code.
VivaceGraph does both. It is a graph database with a Prolog engine and
a rule system built in, in one Common Lisp library. The graph lives in
the engine's own memory-mapped files; there is no other database
underneath.

**Current release: [5.2.1](https://github.com/kraison/vivace-graph/releases/tag/v5.2.1).**

This wiki is this one page. The documentation is on the website, built
from the v5.2.1 tag, and in the repository.

## On the website

- [Try it](https://www.chatsubolabs.com/vivace-graph/try/): install the engine, then try a graph, its
  rules and an agent's memory, in about twenty minutes.
- [Concepts](https://www.chatsubolabs.com/vivace-graph/concepts/): how VivaceGraph works, explained
  without Lisp.
- [Documentation](https://www.chatsubolabs.com/vivace-graph/docs/): the README with the supported Lisps,
  then rules, time travel, guarded queries and the architecture.
- [The developer's manual](https://www.chatsubolabs.com/vivace-graph/docs/manual/): the storage engine,
  transactions, queries, views, replication, backup and recovery.
- [API reference](https://www.chatsubolabs.com/vivace-graph/api/): every exported symbol, one page per
  package.
- [Release notes](https://www.chatsubolabs.com/vivace-graph/news/releases/vivace-graph/): what each
  release changed, and what an upgrade needs.

## In the repository

- [The source at v5.2.1](https://github.com/kraison/vivace-graph/tree/v5.2.1)
- [Issues](https://github.com/kraison/vivace-graph/issues): report a bug or ask a question.
- [Running the tests](https://github.com/kraison/vivace-graph/blob/v5.2.1/tests/README.md)
- [Notes for contributors](https://github.com/kraison/vivace-graph/blob/v5.2.1/docs/codebase-notes.md)

The website's deploy writes this page at each release, so an edit made
here is lost at the next one. Change
[its template](https://github.com/kraison/vivace-graph-site/blob/main/wiki/vivace-graph/Home.md)
instead.
