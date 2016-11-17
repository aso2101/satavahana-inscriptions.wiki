To _refer_ to a person in any context, encode the person's name as `<persName key="pers:NAME-KEY">Name</persName>`, where NAME-KEY is a unique key for that person. I generally prefix the key with the abbreviation of the place where the person's name is attested (e.g., "Sa-" for Sannati, "N-" for Nasik, etc.), to avoid possible duplications. If there are two or more people from the same place who have the same name, I usually suffix "-1" or "-2" to the key.

These keys are defined by `<person>` elements in the database. These `<person>` elements used to be contained in the file contextual/listPerson.xml (which is what $config:person-authority was set to), but now they are each contained in separate files in the contextual/Persons directory (which is what $config:person-authority-dir points to). These files are organized by the PLACE where the person's name is attested. Hence, if the inscription Am1 refers to a person named _Isila_, I will encode that reference as `<persName key="pers:Am-Isila">isila</persName>`, and in the contextual/Persons/Amarāvatī directory, I will create a file named Am-Isila.xml. This file contains the following:

    <person
         xmlns="http://www.tei-c.org/ns/1.0"
         xml:id="Am-Isila">
      <sex value="M"/>
      <persName>Isila</persName>
    </person>

The xml:id of the `<person>` element is the unique key to which the `<persName>` strings refer. The rest of this page will discuss what kind of information this `<person>` element contains, and how to encode relations between people.

# The &lt;person&gt; element

# Relations

