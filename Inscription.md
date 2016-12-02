See the EpiDoc guidelines for general encoding instructions.

Inscription documents have the filename of their ID (e.g., Am473 is Am473.xml) and they all are stored in /data.

# The header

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

# The translation
`<div type="translation">`
