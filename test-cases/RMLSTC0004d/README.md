## RMLSTC0004d

**Title**: Source with an empty value

**Description**: Test that an empty CSV value is a value in an IRI template

**Error expected?** No

**Input**
```
id,name
1,a
,b

```

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "Friends.csv" ];
      rml:referenceFormulation rml:CSV
    ];
  rml:subjectMap [ rml:template "http://example.com/{id}" ];
  rml:predicateObjectMap [
      rml:predicate ex:name;
      rml:objectMap [ rml:reference "name" ]
    ] .

```

**Output**
```
<http://example.com/1> <http://example.com/name> "a" .
<http://example.com/> <http://example.com/name> "b" .

```

