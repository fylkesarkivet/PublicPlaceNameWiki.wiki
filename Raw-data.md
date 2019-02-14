# Raw data

Placename metadata from our [web archive](https://stadnamn.fylkesarkivet.no/) is publicly available as [raw data](https://en.wikipedia.org/wiki/Raw_data). It is available as open [linked data](https://en.wikipedia.org/wiki/Linked_data) in the format of [RDF Turtle](https://www.w3.org/TR/turtle/).

## Permanent identifier

Each placename (thing/resource) has a permanent identifier that is globally unique. It comes in the form of an [Internationalized Resource Identifier (IRI)](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier). The permanent identifier makes it possible to link to our placenames from any system.

Example:

```
https://resource.fylkesarkivet.no/placename/df2d05e0-c3bc-e811-810c-001dd8b71c74#
```

### Permanent identifier link redirect

Any request to a permanent placename identifier will redirect to our publicly available presentation page for the placename, unless the request ask for "Content-Type", "text/turtle", in the header.

“Content-Type: text/turtle” requests will redirect to the public available metadata we have about the placename. Example:

```
https://placename-raw-data.fylkesarkivet.no/placename/rdf-turtle/df2d05e0-c3bc-e811-810c-001dd8b71c74
```

## Placename list

This resource list all placenames in the web archive:

```
https://placename-raw-data.fylkesarkivet.no/placename/rdf-turtle/version-code-graph
```

### Version code

Each identifier comes with a metadata version code. It changes when metadata about the thing have changed in our web archive.

Example:

```
<https://resource.fylkesarkivet.no/placename/df2d05e0-c3bc-e811-810c-001dd8b71c74#> <https://ontology.fylkesarkivet.no/placename#DataVersion> "AAAAAAATQww=".
```

### Q: What placenames are listed in the graph?

A: Both placenames that have published metadata, and the ones that have not, is in the list.

### Q: How are deleted placenames detected?

A: Deleted placenames will just disappear from the list.

## Parse RDF Turtle format

In order to parse the [RDF Turtle format](https://www.w3.org/TR/turtle/), we recommend using [dotNetRDF](http://www.dotnetrdf.org/), a complete library for parsing, managing, querying and writing RDF. See their [documentation on GitHub](https://github.com/dotnetrdf/dotnetrdf/wiki) for examples on how to do this.

## Data set profiles

This data set is published trough these profiles:

* [This publicly available GitHub wiki document](https://github.com/fylkesarkivet/PublicPlacenameWiki/wiki/Raw-data)
* [Åpne offentlige data i Norge (data.norge.no)](https://data.norge.no/data/sogn-og-fjordane-fylkeskommune/metadata-om-stadnamn-fr%C3%A5-fylkesarkivet-i-sogn-og-fjordane)
* [Felles datakatalog (fellesdatakatalog.brreg.no)](https://fellesdatakatalog.brreg.no/datasets/b2e26db1-87e3-40c0-9a34-e02b72be900c)

## Data set included in services

This data set is presented as content through these services:

* [Webarkivet for stadnamn](https://stadnamn.fylkesarkivet.no/)
* [Fylkesatlas (Map layer: Kultur og historie / Stadnamn)](https://www.fylkesatlas.no/)
* TODO: Reestablish data stream to [Europeana Collections (europeana.eu)](https://www.europeana.eu/portal/en)