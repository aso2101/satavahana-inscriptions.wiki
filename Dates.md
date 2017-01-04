See the information on dates at the EpiDoc guidelines [here](http://www.stoa.org/epidoc/gl/latest/supp-historigdate.html) (origDate) and [here](http://www.stoa.org/epidoc/gl/latest/supp-histlocations.html). EpiDoc uses [ISO 8601](https://www.w3.org/TR/NOTE-datetime) dates, which for these purposes means using years in the format XXXX. Year 0 (0000) is an invalid date; use Year 1 (0001) instead.

## Dating methods

**Dates should default to the Western (Gregorian) calendar.** EpiDoc, however, requires the @datingMethod attribute for dates. This attribute points to a `<calendar>` element in the database.

### The Gregorian Calendar 

Use `@datingMethod="cal:gregorian"`. This should be the default dating method. 

### The Śaka Calendar

Use `@datingMethod="cal:śaka"`.

### The Vikrama Calendar

Use `@datingMethod="cal:vikrama"`.

### Regnal years

Use `@datingMethod="cal:regnal"`, and `@datingPoint` should point to the `<person>` entity whose reign provides the dating method. For example:

    <date when-custom="24"
          datingPoint="pers:GpŚrīSātakarṇi"
          datingMethod="cal:regnal">savachare 24</date>

## Approximate dates

When giving a date range in terms of centuries, or parts thereof, use `@precision="medium"`. The text of the `<date>` element should generally use the following format: (early/mid/late) Nth c. BCE/CE, where early corresponds to the first half of the century, late to the second half, and mid to the range 25–75. Ranges can be specified with "to".

    <date notBefore-custom="-0100" 
          notAfter-custom="-0001" 
          precision="medium"
          datingMethod="cal:gregorian">1st c. BCE</date>

    <date notBefore-custom="0001" 
          notAfter-custom="0100" 
          precision="medium"
          datingMethod="cal:gregorian">1st c. CE</date>  

    <date notBefore-custom="-0100" 
          notAfter-custom="0100" 
          precision="medium"
          datingMethod="cal:gregorian">1st c. BCE to 1st c. CE</date> 

    <date notBefore-custom="0001" 
          notAfter-custom="0050" 
          precision="medium"
          datingMethod="cal:gregorian">early 1st c. CE</date>

    <date notBefore-custom="0025" 
          notAfter-custom="0175" 
          precision="medium"
          datingMethod="cal:gregorian">mid 1st c. CE to mid 2nd c. CE</date>

The values of `@evidence` recommended by EpiDoc are: lettering; nomenclature; prosopography; reign; titulature; internal-date; context.

## Durations

See the W3C recommendation on [duration](https://www.w3.org/TR/xmlschema-2/#duration).