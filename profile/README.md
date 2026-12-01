Write a recipe in one app, open it in another.

A CoffeeJSON document carries the dose, the water, the temperature, the grind
and the timed pour schedule, together with the bean it was made from — as a
file, a share link, or a QR code printed on the bag. Every measurement carries
its unit and every category travels as a machine id, so a document written in
one locale reads correctly in another. No server to call, no account to make.

```json
{
  "coffeejson": "1.1",
  "recipes": [
    {
      "title": "Everyday V60",
      "coffee": { "value": 15,  "unit": "gram" },
      "water":  { "value": 250, "unit": "gram" }
    }
  ]
}
```

That is a whole valid document. Everything else is optional.

## Start here

- [**coffeejson.org**](https://coffeejson.org) — what the format is, a
  validator, a document builder, and the
  [showcase](https://coffeejson.org/showcase) of what reads it today.
- [**The specification**](https://github.com/coffeejson-org/coffeejson/blob/main/docs/README.md)
  — seven chapters, the transport binding, and the JSON Schema.
- [**Integration guide**](https://github.com/coffeejson-org/coffeejson/blob/main/docs/integration-guide.md)
  — the consumer and producer checklists, in build order.

## The repositories

[**coffeejson**](https://github.com/coffeejson-org/coffeejson) is the format:
spec prose, JSON Schema, conformance fixtures, registries, the recipe corpus,
and the TypeScript packages `@coffeejson/core` and `@coffeejson/react`.

[**coffeejson-swift**](https://github.com/coffeejson-org/coffeejson-swift) is
the same core for Apple platforms, with no package dependencies.

[**coffeejson-python**](https://github.com/coffeejson-org/coffeejson-python) is
the same core for Python, on PyPI as
[`coffeejson`](https://pypi.org/project/coffeejson/). `pip install coffeejson`.

The agent skills, one per relationship to the format (changing it, adding it to
a product, and turning a published source into a document), live in coffeejson
under
[`plugins/coffeejson`](https://github.com/coffeejson-org/coffeejson/tree/main/plugins/coffeejson).
`npx skills add coffeejson-org/coffeejson`, or install the whole set as a Claude
Code plugin.

## Where it stands

Early. The shape is settled. A minor adds and corrects, a break waits for a
major, and
[what you can rely on today](https://github.com/coffeejson-org/coffeejson/blob/main/docs/spec/07-versioning.md#what-you-can-rely-on-today)
says exactly which parts that covers.

So the format needs another implementation more than it needs another field.
If you build a coffee app, a roaster's site, or a brewing service, open an issue
on [coffeejson](https://github.com/coffeejson-org/coffeejson/issues) — help
writing the importer and the exporter is yours for the asking, and so is an
argument about what the format gets wrong.
[CONTRIBUTING.md](https://github.com/coffeejson-org/coffeejson/blob/main/CONTRIBUTING.md)
has the routes in: spec ambiguities, field proposals, registry entries.

## License

The format — spec prose, JSON Schema, fixtures, registries — is
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Public domain, no
attribution required, no conditions attached. The reference code is
[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).
