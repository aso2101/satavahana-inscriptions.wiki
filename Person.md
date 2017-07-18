# How to refer to persons

To _refer_ to a person in any context, encode the person's name as `<persName key="pers:NAME-KEY">Name</persName>`, where NAME-KEY is a unique key for that person. I generally prefix the key with the abbreviation of the place where the person's name is attested (e.g., "Sa-" for Sannati, "N-" for Nasik, etc.), to avoid possible duplications. If there are two or more people from the same place who have the same name, I usually suffix "-1" or "-2" to the key.

These keys are defined by `<person>` elements in the database. These `<person>` elements used to be contained in the directory `contextual/Persons`. That directory contains a number of subdirectories where person records related to each place are found (the directory structure is merely for convenience). Each `<person>` element will eventually be contained in its own TEI document, whose structure is outlined below.

The xml:id of the `<person>` element is the unique key to which the `<persName>` strings refer. The rest of this page will discuss what kind of information this `<person>` element contains, and how to encode relations between people.

# The &lt;person&gt; element

The `<person>` element is contained in a `<listPerson>` element in the body of the TEI text. Every `<person>` element needs to have an `@xml:id`, which is what the value of `@key` in `<persName>` elements points to. Here is an example:

    <person xml:id="K-Kṣudrayakṣa">
      <sex value="M"/>
      <persName xml:lang="san-Latn" cert="low">Kṣudrayakṣa</persName>
      <persName xml:lang="pra-Latn" cert="low">Chullayakkha</persName>
      <persName xml:lang="pra-Latn">Chulayakha</persName>
      <residence>
        <placeName key="pl:Dhenukākaṭa">Dhenukākaṭa</placeName>
      </residence>
      <trait type="ethnicity" key="terms:Yavana">
        <desc>Yavana</desc>
      </trait>
    </person>

## Gender
Use `<sex value="M"/>` or `<sex value="F"/>` as the first child element of `<person>`.

## Names
There is no commonly agreed upon standard for the representation of names in the Middle Indic inscriptions. We recommend encoding (1) the actually-attested form, (2) a ‘Middle Indic’ reconstruction, restoring geminates and missing _anusvāras_, and (3) a Sanskrit reconstruction. My practice has been to use the Sanskrit reconstruction for the ID, but in fact the program will take the first `<persName>` element as the ‘primary’ name (to display at the top of the page. Thus we recommend encoding (1), (2), and (3) in that order.

These three levels will be encoded as follows:

    <persName type="pra-Latn">Chulayakha</persName>
    <persName xml:lang="pra-Latn" type="pra-reconstruction">Chullayakkha</persName>
    <persName xml:lang="san-Latn" type="san-reconstruction">Kṣudrayakṣa</persName>

i.e., the first (actually-attested) form has no special `@type`; the second has the `@type='pra-reconstruction'`, and the third has the `@type='san-reconstruction'`. All Middle Indic forms, whether attested or reconstructed, use the language attribute `@xml:lang='pra-Latn'`, and all Sanskrit forms, whether attested or reconstructed, use the language attribute `@xml:lang='san-Latn'`.

The `Middle Indic reconstruction` is meant to be only a phonologically more transparent form of the exact same name that is actually attested. 

In case the form of the name is particularly uncertain, use `@cert='low'`.

## Place of origin
Use the following format:

    <residence>
      <placeName key="pl:Dhenukākaṭa"/>
    </residence>

## Social states 
For ‘social identifiers,’ we use `<state>`

## Political states (including titles)

    <state type="political" key="terms:Bhojaka">
      <desc>Bhojaka</desc>
    </state>

## Family affiliations
When a person is described as belonging to a particular family (or kinship group), often with a name in the genitive plural, we write this using the following format:

    <state type="familial">
      <desc>Mahākulakiya</desc>
    </state>

Note that the family name is in the stem form in the `<desc>` element, not in the genitive plural form; it is also unnormalized.

## Occupations
For occupations, we use `<occupation>` with a link to a list of occupations:

    <occupation key="terms:Śreṣṭhin">
      <desc>Śreṣṭhin</desc>
    </occupation>

## Religious affiliations

# Relations

