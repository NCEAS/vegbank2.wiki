(The classification of entity types below is a bit over-simplistic, but I think still useful.)

Note: VegBank 1.0 examples below are based on [this plot observation](http://vegbank.org/get/comprehensive/observation/113011).

## Strong entities

### Named Place

```json
{
  "placeSystem": "region|state|province",
  "placeName": "South Carolina",
  "placeCode": "n-us-sc",
  "reference": {`reference`},
  "accession Code": "VB.NP.411.SOUTHCAROLINA"
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/namedplace/411)

---

### Plant name

```json
{
  `tbd`,
}
```

---

### Community name

```json
{
  `tbd`,
}
```

---

### Reference Party

```json
{
  `tbd`,
  "accessionCode": "..."
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/party/512)

---

### Plant Concept

```json
{
  "plantName": "Carya glabra",
  "reference": {`reference`},
  "accession Code": "urn:lsid:cvs.bio.unc.edu:reference:36538-{7AC65A89-7222-4B0A-A501-F25E17C1BD6F}"
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/plantconcept/391533)

---

### Community concept

```json
{
  "name": "Quercus hemisphaerica - Magnolia grandiflora - Carya pallida / Vaccinium arboreum / Chasmanthium sessiliflorum Forest",
  "reference": {`reference`},
  "description": "This association represents upland forests with diverse overstory composition found in fire-protected areas of the Coastal Plain of South Carolina, Georgia and Florida, and possibly adjacent areas. Stands have been documented on gentle slopes on stream and river bluffs and near sinkholes. A number of different species may be encountered in the overstory of these stands; <i>Quercus hemisphaerica</i> is possibly the most constant and differential species. Other tree species may include <i>Pinus taeda, Magnolia grandiflora, Carya glabra, Carya pallida</i>, and <i>Quercus nigra</i>. In addition, <i>Quercus hemisphaerica</i> is common in all strata. Typical shrubs and small trees include <i>Persea borbonia, Persea palustris, Symplocos tinctoria</i>, and <i>Vaccinium arboreum</i>. Common shrubs are <i>Vaccinium arboreum, Vaccinium stamineum</i>, and <i>Serenoa repens</i>. Typical herbs include <i>Chasmanthium laxum, Chasmanthium sessiliflorum, Mitchella repens, Elephantopus elatus</i>, and <i>Dichanthelium commutatum</i>.",
  "accession Code": "urn:lsid:vegbank.org:commConcept:33565-{6565F58F-E088-4C65-866B-E6C512E078EA}"
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/commconcept/45970)

- Main table: `commConcept`
- Join table: `commName`

---

### Party

```json
{
  `tbd`,
  "accessionCode": "..."
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/party/512), [_example2_](http://vegbank.org/get/std/party/191319))

---

### Reference

```json
{
  "shortName": "NatureServe Biotics 2019",
  "title": "Biotics Database",
  "pubDate": "01-May-2019",
  "publisher": "NatureServe",
  "url": "http://www.natureserve.org/conservation-tools/biotics-5",
  "accessionCode": "urn:lsid:vegbank.org:reference:36553-{79672A9E-3159-4713-B8C2-16F22FD013F4"
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/reference/36553)

---

### Stratum Method

```json
{
  "stratumMethodName": "Carolina Vegetation Survey",
  "stratumMethodDescription": "Stratum heights are constructed to reflect the vegetation of the plot. Foliage is then determined to belong to a stratum based only on height of the foliage, not the individual. Lifeform is not considered. An individual's foliage may be broken into different strata.",
  "reference": {`reference`},
  "StratumTypes": [
    {
      "stratumIndex": "E",
      "stratumName": "Emergent",
      "stratumDescription": "Foliage generally greater than 35m high"
    },
    {
      "stratumIndex": "H",
      "stratumName": "Herb",
      "stratumDescription": "Foliage generally less than 0.5m high"
    },
  ],
  "accessionCode": "VB.SM.1.CAROLINAVEGETAT"
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/stratummethod/1)

---

### Cover Method

```json
{
  "coverType": "Carolina Vegetation Survey",
  "reference": {`reference`},
  "CoverTypes": [
    {
      "coverCode": 1,
      "lowerLimit": 0,
      "upperLimit": 0.1,
      "coverPercent": 0.05,
      "indexDescription": "trace"
    },
    {
      "coverCode": 2,
      "lowerLimit": 0.1,
      "upperLimit": 1,
      "coverPercent": 0.505,
      "indexDescription": "0-1 percent"
    },
  ],
  "accessionCode": "VB.CM.1.CAROLINAVEGETAT"
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/covermethod/1)

---

### Project

```json
{
  `tbd`,
  "accessionCode": "..."
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/std/project/10525)

---

## Weak independent entities

### Taxon Observation

_Bound to a **Plot Observation**_
```json
{
  "plotObservation": `plotObservation`,
  "authorPlantName": "Carya glabra (P. Mill.) Sweet",
  "reference": `reference`,
  "taxonInferenceArea": "1000 m²",
  "accessionCode": "[...](urn:lsid:cvs.bio.unc.edu:taxonObservation:40468-{62AA9F79-503C-4C11-89EF-74CB35BCACAC}2)"
}
```
[_VegBank 1.0 example_](http://vegbank.org/get/detail/taxonobservation/1865735)

---

### Community Classification

_Bound to a **Plot Observation**_
```json
{
  "plotObservation": `plotObservation`,
  "classStartDate": "10-Jun-2015",
  "inspection": "no",
  "tableAnalysis": "no",
  "multivariateAnalysis": "no",
  "CommunityInterpretations": [
    `CommunityInterpretation`,
    `CommunityInterpretation`
  ],
  "ClassificationContributors": [
    `party`,
    `party`
  ],
  "accessionCode": ""
```
[_VegBank 1.0 example_](http://vegbank.org/get/detail/commclass/146833)

---

## Associative entities

### Taxon Interpretation

_Bound to both a **Plant Concept** and a **Taxon Observation** (and possibly a **Stem Location**), along with an associated **Party** and **Role** (and possibly **Reference**)_
```json
{
  "plotObservation": `plotObservation`,
  "taxonObservation": `taxonObservation`,
  "plantConcept": `plantConcept`,
  "interpretationDate": "01-Oct-2008",
  "Party": `party`,
  "Role": `role`,
  "interpretationType": "Taxonomic revision",
  "originalInterpretation": "no",
  "currentInterpretation": "no",
  "taxonFit": "Good answer",
  "taxonConfidence": "High",
  "notesPublic": "f",
  "notesMgt": "f",
  "revisions": "f",
  "accessionCode": "urn:lsid:cvs.bio.unc.edu:taxonInterpretation:40468-{6AA6BBAD-06D2-4494-9733-E4CAFDA299B0}"
```
[_VegBank 1.0 example_](http://vegbank.org/get/detail/taxoninterpretation/2182699)

---

### Community Interpretation
_Bound to both a **Community Concept** and a **Community Classification** (and possibly a **Reference**)_
```json
{
  "communityClassification": `communityClassification`,
  "communityConcept": `communityConcept`,
  "classFit": 4,
  "classConfidence": "",
  "communityAuthorityReference": `reference`,
  "typal`: "no"  ## where does this come from??
}
```
_VegBank 1.0: Embedded in [Community Classification view](http://vegbank.org/get/detail/commclass/48328)?_

---

### Classification Contributor
_Bound to both a **Community Classification** and a **Party**  (and possibly a **Role**)_
```json
{
  `tbd`
}
```
_VegBank 1.0: Embedded in [Community Classification view](http://vegbank.org/get/detail/commclass/48328)?_