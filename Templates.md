_(paste your proposed templates here)_

Placeholders have the form `*PLACEHOLDER*`.

### General Template

    @prefix : <*NANOPUB-URI*> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    @prefix np: <http://www.nanopub.org/nschema#> .
    @prefix dc: <http://purl.org/dc/terms/> .
    @prefix pav: <http://swan.mindinformatics.org/ontologies/1.2/pav/> .
    @prefix orcid: <http://orcid.org/> .
    *ADDITIONAL-NAMESPACES*
    
    :Head {
        : a np:Nanopublication .
        : np:hasAssertion :Ass .
        : np:hasProvenance :Prov .
        : np:hasPublicationInfo :Info .
    }

    :Ass {
        *ASSERTION-TRIPLES*
    }

    :Prov {
        *PROVENANCE-TRIPLES*
    }

    :Info {
        : dc:created "*TIMESTAMP*"^^xsd:dateTime .
        : pav:createdBy orcid:*ORCID-OF-CREATOR* .
        : pav:authoredBy orcid:*ORCID-OF-AUTHOR* .
        *ADDITIONAL-AUTHORS-AND-CREATORS*
    }