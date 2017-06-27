See the EpiDoc guidelines for general encoding instructions.

Inscription documents have the filename of their ID (e.g., Am473 is Am473.xml) and they all are stored in /data.

# The header
`<teiHeader>`

## The source description
`<sourceDesc>`

To describe the *support* we use a number of project-internal conventions. The basic format of the support description is:
```
<supportDesc>
  <support>
    <p><material>Ivory</material> <objectType>seal</objectType>; <dimensions unit="cm"><width="X"/><height="Y"/><depth="Z"/></dimensions>.</p>
  </support>
</supportDesc>
```
The support thus includes information about the *size* of the object (in the `<dimensions`> tag, its material, and what type of object it is. Possible values for `<objectType>` are:
* Memorial pillar, Āyaka pillar, Maṇḍapa Pillar, Pillar: consolidate?
* Copper plates
* Chattra
* Slab (probably differentiate into floor slab, encasement slab, etc.)
* Seal
* Pilaster
* Beam
* Image (of what?)
* Buddhapāda

# The bibliography
`<div type="bibliography">`

# The commentary
`<div type="commentary">`
 
# The edition
`<div type="edition">`

For the critical apparatus, I use the [parallel segmentation](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/TC.html#TCAPPS) approach.
* Variant readings: use `<app><lem source="#SOURCE1">ACCEPTED READING</lem><rdg source="#SOURCE2">VARIANT READING</rdg></app>`. 
* Generally when reporting the authority of a reading, use @source for bibliography items, @resp for persons, and @wit for documentary witnesses. If the reading is reported in a publication, use @source with a pointer to the @xml:id of that publication in the database. Hence @source="#N" refers to Senart's article on the Nasik inscriptions.
* For corrections to the text, use `<choice><sic>WHAT IS READ</sic><corr>WHAT IT SHOULD BE CORRECTED TO</corr></choice>`.
* For text supplied by the editor, use `<supplied>...</supplied>` (@reason can be either "lost" or "omitted").

Expected search behavior:
* "lopayet" should match `'lopaye<supplied reason="omitted">t</supplied>'`
* "kāritāni" should match `'<supplied reason="lost">kāri</supplied>tāni'`
* "asavārikiniya" should match `'asavā<unclear>r<unclear>ikiniya'`
* "parihareṭha" (but not "pariharatha" or "parihereṭha") should match `'pari<app><lem>hareṭha</lem><rdg source="#G">haratha</rdg><rdg source="#AS">hereṭha</rdg></app>'` (N5)
* "gaṇakasa" should NOT match `'<app><lem source="#ARIE1966"><gap reason="lost" quantity="unknown" unit="character"/></lem><rdg source="#Sarma1993">gaṇakasa</rdg></app>'` (SaE18)
* "pujitinā" should NOT match `'<app><lem>sujivinā</lem><rdg source="#G">pu<unclear>va</unclear>jitinā</rdg><rdg source="#AS">pujitinā</rdg></app>'` (N5)
* I'm not sure what the expected behavior for choice/sic and choice/corr is right now.

# The apparatus
```
<div type="apparatus">
  <listApp>
    <app loc="1">
      <lem source="bibl:source1">LEMMA READ IN THE TEXT</lem>
      <rdg source="bibl:source2 bibl:source2">VARIANT READING</rdg>
    </app>
  </listApp>
</div>
```
Each apparatus entry is contained in an `<app>` element, which is contained within a `<listApp>` element. The `<app>` element has a `@loc` value corresponding to the line of text (or other reference point) where the variation occurs. The `<app>` element typically has one `<lem>` element (the lemma) and one or more `<rdg>` elements, which give variant readings. The *source* of the reading is usually specified with a bibliographic reference given in the `@source` attribute.

# The translation
`<div type="translation">`
