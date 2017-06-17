# Processing Model: Introduction
This project uses the TEI Processing Model implemented in the [TEI Publisher](http://teipublisher.com/index.html) application. For a general introduction to the Processing Model, see [this presentation](http://tei.it.ox.ac.uk/Talks/2015-08-maynooth/simple.html) by Magdalena Turska.

The Processing Model renders a TEI document into some output format, such as HTML or PDF. In this respect it is like XSLT. However, unlike XSLT, it does not specify the output rendition directly from the TEI source, but interprets the TEI source according to abstract _behaviours_ defined in an **ODD* file. These behaviours are then used to generate output in a variety of formats, using the XQuery libraries in the TEI Publisher application.

The main advantages of using the Processing Model are the following:
* **One Document (mostly) Does it all**: The **ODD** has the capacity to specify the *schema* of a document, the *documentation* for all of its elements and attributes, and their *behaviour* in various output formats. In addition to integration across these three functions, the Processing Model allows for integration within them. For example, instead of having to specify three different behaviours, in three different XSLT files, for the same element, the ODD can simply specify an abstract behaviour, and on the basis of this one specification, TEI Publisher's scripts will automatically generate transformations for each of the desired output formats. Sometimes, however, you'll have to define custom behaviours that aren't already defined in the TEI Publisher libraries. But the point of the Processing Model is that you define your own behaviours only if you absolutely have to: "80% of the time," says Magdalena Turska, the default behaviours will do what you want them to do.
* **Chained Processing**. The ODD format is designed to *modify* existing specifications. This makes it suitable for *chained processing*: rather than write an entirely new document, you can add your modifications on top of an existing document. If another project uses an ODD that you find mostly suitable, you can simply use it, with a few customizations on top, without having to copy everything into a new document.

# Specifying the ODDs to be used
The "main" ODD that we will use in this project is called `sai-customizations.odd`. It is found in `resources/odd`. This file is called 'customizations' because it builds on an existing ODD, namely, `hisoma-epigraphy.odd`, which is found in the same folder. The relationship between the two is specified in `sai-customizations.odd` under the `<schemaSpec>` element: 

`<schemaSpec start="TEI teiCorpus" source="hisoma-epigraphy.odd" ident="sai-customizations">`

The Processing Model will use this as the main ODD by checking the following variable in `config.xql`:

`declare variable $config:odd := "sai-customizations.odd";`

Finally, you should set the namespace and filenames of the derived processing scripts in `pm-config.xql`.

# Regenerating the output rendition scripts
Now, whenever you make changed to `sai-customizations.odd`, the new behaviours will be used in the application—but only after the processing scripts are regenerated. To do that, run `regenerate.xql` by going to:

http://localhost:8080/exist/apps/SAI/modules/lib/regenerate.xql