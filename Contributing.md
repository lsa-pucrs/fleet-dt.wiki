# Contributing

This repository implements a published paper. Every number in the code that
also appears in the manuscript is a claim someone can check.

**A change that touches a published figure cites the section and equation of
revision `-10` in its commit message.** When the manuscript revision changes,
`FDT_PAPER_REVISION` changes with it and `make test` reports the mismatch.

Before a pull request:

```bash
make clean && make
make syntax
```

Full guide: [`CONTRIBUTING.md`](https://github.com/lsa-pucrs/fleet-dt/blob/master/CONTRIBUTING.md).
