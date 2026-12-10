
Downloadable mappings between HS and CPC: https://unstats.un.org/unsd/classifications/econ

Publishing the built RDF to Fuseki: [README-deploy.md](README-deploy.md).

## In-repo RDF snapshots

Each mapping directory carries a `make snapshot` goal that builds the final
RDF (if needed) and copies it into that directory's `snapshot/`, overwriting
any previous copy. These converted files are published directly in this repo,
as long as they stay small — the working assumption is under 10 MB per file.
A mapping whose RDF grows beyond that should drop its `snapshot` goal and be
published to Fuseki via [README-deploy.md](README-deploy.md) instead.

