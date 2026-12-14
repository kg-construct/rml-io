## RMLTTC0004h

**Title**: Target N-Triples with a named graph

**Description**: Test that a quad in a named graph for an N-Triples Target is an error

**Error expected?** Yes

**Input**
```
[{}]

```

**Mapping**
```
@prefix formats: <http://www.w3.org/ns/formats/> .
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "Friends.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:constant ex:s; rml:logicalTarget <#TargetDump1> ];
  rml:predicateObjectMap [
      rml:predicate ex:p;
      rml:objectMap [ rml:constant "v" ];
      rml:graphMap [ rml:constant ex:G ]
    ] .

<#TargetDump1> a rml:LogicalTarget;
  rml:target [ a rml:Target, rml:FilePath; rml:root rml:CurrentWorkingDirectory; rml:path "./dump1.nt" ];
  rml:serialization formats:N-Triples .

```

