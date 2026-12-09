## RMLTTC0003b

**Title**: Overriding Targets: Join with a Parent Subject Map Target

**Description**: Test that the triples of a join are not exported to the Target of the parent subject map

**Error expected?** No

**Input**
```
{"parents": [{"pid": 1}], "children": [{"cid": 9, "pid": 1}]}

```

**Mapping**
```
@prefix formats: <http://www.w3.org/ns/formats/> .
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<TriplesMapC> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "Friends.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$.children[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/c/{$.cid}" ];
  rml:predicateObjectMap [
      rml:predicate ex:ref;
      rml:objectMap [ a rml:RefObjectMap; rml:parentTriplesMap <TriplesMapP>;
          rml:joinCondition [ rml:child "$.pid"; rml:parent "$.pid" ] ]
    ] .

<TriplesMapP> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "Friends.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$.parents[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/p/{$.pid}"; rml:class ex:Parent; rml:logicalTarget <#TargetDump1> ] .

<#TargetDump1> a rml:LogicalTarget;
  rml:target [ a rml:Target, rml:FilePath; rml:root rml:CurrentWorkingDirectory; rml:path "./dump1.nq" ];
  rml:serialization formats:N-Quads .

```

**Output 1**
```
<http://example.com/c/9> <http://example.com/ref> <http://example.com/p/1> .

```

**Output 2**
```
<http://example.com/p/1> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://example.com/Parent> .

```

