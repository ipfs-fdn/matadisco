Matadisco
=========

Matadisco makes datasets more discoverable. It uses [ATProto] for publishing records that point to the metadata.

For more details about the background and the ideas behind the project refer to the [announcement blog post of the IPFS Foundation] as well as a [more technical one at @vmx' blog].

This is the central entry point for the Matadisco project. It's the place to discuss ideas and issues.


Lexicon schema
--------------

The central piece of Matadisco is the [Lexicon schema]. To make it easier to read, the [MLF] syntax is used:

```mlf
/// A Matadisco record
@key("any")
record matadisco {
    /// The time the original metadata/data was published
    publishedAt!: Datetime,
    /// A URI that links to resource containing the metadata
    resource!: Uri,
    preview: preview,
    tags: tags,
}

/// Preview of the data
def type preview = {
    /// The media type the preview has
    mimeType!: string,
    /// The URL to the preview
    url: Uri,
};

/// Tags that describe the metadata. A tag might have a corresponding top-level key with the same name.
def type tags = tag[] constrained {
    maxLength: 20,
};

/// A single tag
inline type tag = string constrained {
    minLength: 1,
    maxLength: 200,
};
```

See [cx.vmx.matadisco.json] for the ATProto Lexicon schema in its usual JSON format.

This Lexicon is expected to evolve when more people start using it to publish data. You can already add arbitrary fields to ATProto records, but it would make sense to work together on common fields to increase interoperability on those.

Generating the JSON format from MLF file (it's expected that Rust is setup properly):

```console
> cargo install --git https://tangled.org/stavola.xyz/mlf mlf-cli
> mlf generate lexicon --input cx.vmx.matadisco.mlf  --output ./ --flat
```


Best practices using the schema
-------------------------------

If you want to start publishing Matadisco records for your metadata, here are some best practices. They will evolve over time, so if you have any to add, please open a PR.


### Top-level properties

ATProto lets records carry arbitrary top-level properties beyond the Lexicon schema, and you can (and should) use that to attach domain-specific data. However, we want to minimize the risk that a future version of this Lexicon could introduce a property with the same name, which make your record fail schema validation. Here are some recommendations:

 - **Use top-level properties sparsely.**
 - **Use specific names, not generic ones.** Good: `iiif`, `csw`, `sentinel-2`. Bad: `metadata`, `information`, `record`, `extra`. Specific names are far less likely to collide with a future Lexicon field.
 - **Always have a corresponding tag.** This way a consumer can easily filter on tags first and decide whether a record is of interest. Such a consumer might then even offer special functionality for certain tags and check whether there's a top-level property with more information.
 - **Use the [`$type`] property to identify your interpretation of the data.** Different producers could unknowingly use a top-level property of the same name. Doing so ensures that the data stored there can be processed in the intended way. The Lexicon doesn't need to be formally published for this to help, the identifier alone is useful to consumers.
 - **Include only a useful subset of the original metadata.** The idea is to include enough information to be useful for general consumers, e.g. for filtering. Leave the full detail in the source record, which can be fetched when needed.


### Tags

Tags are the primary filtering surface for records.

 - A tag might have a corresponding top-level property with additional data.
 - If your metadata already contains tags/keywords, promote them to the top-level tags.
 - Use at least one specific tag for your collection. It should match your data narrowly enough to enable easy filtering without looking into too much detail. For example, if you publish from a specific data portal, use its name. If you publish satellite imagery, use the mission's name.


### Resource

The resource is a single entry point to the original source document.

 - Point it to the rawest/most original form. Metadata records often have different representations. Use the one that contains the most information and, ideally, is easily machine-readable.


### Record key

ATProto's default [record key] is timestamp-based, which is useful because the newest records sort first. Matadisco, however, also allows arbitrary keys.

 - If your metadata record has a unique identifier, use it as the record key. That is useful for idempotent imports. It also lets you easily update the corresponding Matadisco record if the upstream metadata changes.


Publishing data
---------------

Publishing Matadisco records needs some service to run. Ideally it's integrated directly into the publishing pipeline of the metadata records themselves. Though you can also run a third party service. Projects doing that (please open a PRs to add your own project):

 - [sentinel-to-atproto]: Publishes records sourced from [Element 84's Earth Search STAC catalogue]. It's using a scheduled [Cloudflare Worker] that queries the catalogue every few minutes.
 - [gdi-de-csw-to-atproto]: Publishes records sourced from the [German geodata catalogue geodatenkatalog.de]. It's using schduled GitHub workers. The the XML based [CSW] requests needs a bit of processing and sometimes thousands of records get updated at once.They are then published stretched over a longer period of time.


Consuming data
--------------

Metadisco records can be used to build your own portals or workflows.

 - [matadisco-viewer]: Very basic viewer of all incoming Metadisco records in real-time.


[ATProto]: https://atproto.com/
[announcement blog post of the IPFS Foundation]: https://ipfsfoundation.org/matadisco-can-we-bootstrap-public-data-discovery-with-atproto/
[more technical one at @vmx' blog]: https://vmx.cx/cgi-bin/blog/index.cgi/matadisco%3A2026-03-23%3Aen%2CATProto%2Cgeo
[Lexicon Schema]: https://atproto.com/specs/lexicon
[MLF]: https://mlf.lol/
[cx.vmx.matadisco.json]: cx.vmx.matadisco.json
 [sentinel-to-atproto]: https://github.com/vmx/sentinel-to-atproto/
[Element 84's Earth Search STAC catalogue]: https://radiantearth.github.io/stac-browser/#/external/earth-search.aws.element84.com/v1/collections/sentinel-2-l2a
[Cloudflare Worker]: https://workers.cloudflare.com/
[gdi-de-csw-to-atproto]: https://github.com/vmx/gdi-de-csw-to-atproto/
[German geodata catalogue geodatenkatalog.de]: https://www.gdi-de.org/en/practice-projects/technical-components/spatial-data-catalogue
[CSW]: https://en.wikipedia.org/wiki/Catalogue_Service_for_the_Web
[matadisco-viewer]: https://github.com/vmx/matadisco-viewer/
[record key]: https://atproto.com/specs/record-key
[`$type`]: https://atproto.com/specs/lexicon#when-to-use-type
