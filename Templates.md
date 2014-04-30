_(paste your proposed templates here)_

Placeholders have the form `*PLACEHOLDER*`.


Complete Templates
------------------

A general template:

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


Assertion Templates
-------------------

_(...)_


Provenance Templates
--------------------

Assertion was based on a scientific article identified by a DOI:

    @prefix prov: <http://www.w3.org/ns/prov#> .

    :Prov {
        :Ass prov:hadPrimarySource <http://dx.doi.org/*DOI*> .
    }

Assertion was based on a PubMed article:

    @prefix prov: <http://www.w3.org/ns/prov#> .

    :Prov {
        :Ass prov:hadPrimarySource <http://www.ncbi.nlm.nih.gov/pubmed/*PMID*> .
    }

With quoted text:

    @prefix prov: <http://www.w3.org/ns/prov#> .

    :Prov {
        :Ass prov:hadPrimarySource *ARTICLE-URI* .
        :Ass prov:wasDerivedFrom [ prov:value "*QUOTED-TEXT*" ; prov:wasQuotedFrom *ARTICLE-URI* ] .
    }


Publication Info Templates
--------------------------

_(...)_