_(paste your proposed templates here)_

Placeholders have the form `*PLACEHOLDER*`.


Complete Templates
------------------

A general template:

    @prefix : <*NANOPUB-URI*> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    @prefix np: <http://www.nanopub.org/nschema#> .
    @prefix dct: <http://purl.org/dc/terms/> .
    @prefix prov: <http://www.w3.org/ns/prov#> .
    @prefix pav: <http://swan.mindinformatics.org/ontologies/1.2/pav/> .
    @prefix orcid: <http://orcid.org/> .
    *ADDITIONAL-NAMESPACES*
    
    :Head {
        : a np:Nanopublication .
        : np:hasAssertion :Assert .
        : np:hasProvenance :Prov .
        : np:hasPublicationInfo :Info .
    }

    :Assert {
        *ASSERTION-TRIPLES*
    }

    :Prov {
        *PROVENANCE-TRIPLES*
    }

    :Info {
        : dct:created "*TIMESTAMP*"^^xsd:dateTime .
        : pav:createdBy orcid:*ORCID-OF-CREATOR* .
        : pav:authoredBy orcid:*ORCID-OF-AUTHOR* .
        *ADDITIONAL-AUTHORS-AND-CREATORS*
    }

(...)


Assertion Templates
-------------------

(...)


Provenance Templates
--------------------

Assertion was based on a scientific article identified by a DOI:

    :Prov {
        :Assert prov:hadPrimarySource <http://dx.doi.org/*DOI*> .
    }

Assertion was based on a PubMed article:

    :Prov {
        :Assert prov:hadPrimarySource <http://www.ncbi.nlm.nih.gov/pubmed/*PMID*> .
    }

With quoted text:

    :Prov {
        :Assert prov:hadPrimarySource *ARTICLE-URI* .
        :Assert prov:wasDerivedFrom [ prov:value "*QUOTED-TEXT*" ; prov:wasQuotedFrom *ARTICLE-URI* ] .
    }

Assertion was derived from a resource (SOURCE-ENTITY), such as a data set, by an activity (SOURCE-ACTIVITY), such as an automated analysis run on that data set:

    :Prov {
        :Assert prov:wasDerivedFrom *SOURCE-ENTITY* .
        :Assert prov:wasGeneratedBy *SOURCE-ACTIVITY* .
    }

(...)


Publication Info Templates
--------------------------

Minimal publication info:

    :Info {
        : dct:created "*TIMESTAMP*"^^xsd:dateTime .
        : pav:createdBy orcid:*ORCID-OF-CREATOR* .
    }

Multiple creators and authors:

    :Info {
        : dct:created "*TIMESTAMP*"^^xsd:dateTime .
        : pav:createdBy orcid:*ORCID-OF-CREATOR1* , orcid:*ORCID-OF-CREATOR2* , orcid:*ORCID-OF-CREATOR3* *MORE-CREATORS* .
        : pav:authoredBy orcid:*ORCID-OF-AUTHOR1* , orcid:*ORCID-OF-AUTHOR2* , orcid:*ORCID-OF-AUTHOR3* *MORE-AUTHORS* .
    }

License:

    :Info {
        *AS-ABOVE*
        : dct:rights *LICENSE-URI* .
        : dct:rightsHolder *RIGHTSHOLDER-URI* .
    }

(...)
