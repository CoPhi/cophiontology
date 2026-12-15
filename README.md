# CoPhi ontology

> **About this guide**  
> LuCa, an AI agent powered by OpenAI models, generated this guide from the ontology definitions in [cophi.ttl](cophi.ttl). The worked example is illustrative. For the authoritative definitions of CoPhi classes and properties, consult the Turtle file directly.

[**cophi.ttl**](cophi.ttl) is an experimental OWL vocabulary for computational philology, serialized in RDF Turtle. It lets editors distinguish what they see in a document, what they establish in a text, and what they analyze linguistically.

## One word, three layers

Consider *uirumque* in Virgil, *Aeneid* 1.1. Suppose a witness reads `VIRVMQVE`. An editor transcribes it as `uirumque`, while a linguistic analysis separates `virum` and the enclitic `que`. The witness and identifiers below are illustrative.

| Class | What the identifier denotes | Example |
| --- | --- | --- |
| `DocumentToken` | A graphic unit identified in a particular witness | `VIRVMQVE` |
| `TextToken` | A unit established by the editor | `uirumque` |
| `LinguisticToken` | A unit of linguistic analysis | `virum` or `que` |

All three classes are subclasses of `Token`, which is a subclass of `CharacterSequence`. Give each unit its own identifier, even when two units have identical spellings. Use `rdf:value` for the character sequence. The vocabulary also distinguishes `EditedTextToken` and `CriticalTextToken` as subclasses of `TextToken`.

## Try it locally

Download [cophi.ttl](cophi.ttl). In the same directory, install RDFLib with `python -m pip install "rdflib>=7,<8"`. Save the following as `example.py` and run `python example.py`. The script reads the local graph without resolving external imports.

The prefix `cp:` identifies CoPhi terms. The two linking properties `ex:readAs` and `ex:analyzedAs` belong **only to this example**. They let us query correspondences across layers while keeping the ontology unchanged.

```python
from rdflib import Graph

g = Graph().parse("cophi.ttl", format="turtle")
g.parse(data="""
    @prefix cp: <http://cophilab.eu/ontologies/cophi/> .
    @prefix ex: <https://example.org/aeneid/> .
    @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

    ex:d1 a cp:DocumentToken ;
        rdf:value "VIRVMQVE" ;
        ex:readAs ex:t1 .
    ex:t1 a cp:TextToken ;
        rdf:value "uirumque" ;
        ex:analyzedAs ex:l1, ex:l2 .
    ex:l1 a cp:LinguisticToken ; rdf:value "virum" .
    ex:l2 a cp:LinguisticToken ; rdf:value "que" .
""", format="turtle")

for row in g.query("""
    PREFIX cp: <http://cophilab.eu/ontologies/cophi/>
    PREFIX ex: <https://example.org/aeneid/>
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    SELECT ?graphic ?reading ?word WHERE {
        ?d a cp:DocumentToken ; rdf:value ?graphic ; ex:readAs ?t .
        ?t a cp:TextToken ; rdf:value ?reading ; ex:analyzedAs ?l .
        ?l a cp:LinguisticToken ; rdf:value ?word .
    }
    ORDER BY ?l
"""):
    print(*row)
```

Expected output

```text
VIRVMQVE uirumque virum
VIRVMQVE uirumque que
```

The two rows share a documentary unit and an editorial reading. Only the linguistic unit changes. The query sorts by identifier for reproducibility. RDF triples do not encode reading order.

## Adapting the example

- Replace `ex:` with a namespace you control. Keep the CoPhi namespace exactly as written, including the final slash.
- For a word split across lines, try linking two documentary units to the same text unit. For a part–whole relation within a token, use `cp:has_token_part`. A correspondence across layers need not imply a part–whole relation.
- Use `cp:has_token_type` to link a token to a resource of class `cp:TokenType`. Keep project-specific alignment rules and provenance in a separate graph or vocabulary.

## Prototype limits

The file declares imports for the Critical Edition Ontology, CIDOC CRM, CRMtex and SSHOC. The example requires neither a reasoner nor access to those imports.

Before using an OWL 2 DL reasoner, review four IRIs currently declared as both object and datatype properties. These are `cp:has_document_position`, `cp:has_text_position`, and the GeoSPARQL terms `as_linestring` and `as_polygon`. The example avoids these properties. Parsing the Turtle file checks syntax only.
