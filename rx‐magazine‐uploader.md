### General


SEE This video first!!!: https://capture.dropbox.com/yVWOzjMrmYBBTsR7

Each month the editors use our [magazine uploader](http://185.36.116.223/magazine-uploader/#/) tool to upload and
store the content to the legacy bluedot database

the importer does the following things:

During the importing of each issue the editor has to:
- choose a file to upload
- choose the title of magazine (two title option in total)
- type the issue number
- after those steps a basic validation process is run to make sure the
    file is valid
- the file is then split into multiple article "fragments" 
- the editor has to go through each article and add the following
    information
  + composition (author, judge, lawyer etc), these are all sourced from
      person and role taxonomies of the DB
  + manually type the starting page of each article
  + manually assign a thematic code to each article from a dropdown list



After these steps are complete for each article then the content can be
published to the DB.

### Articles Theory  (3 in total in nov 2020 poinika issue)
- the theory section starts with `<h1 class="_rubrika_ArticleTheory">`
- each article starts with `<h1 class="ArticleTheory_Title">`

### Articles  Scientific (0 in total in nov 2020 poinika issue)

see the other magazine title (chronika idiotikou dikaiou)

there maybe multiple scientific sections each section starts with

```
<h1 class="_rubrika_ArticleScientific" lang="en-US">ΒΙΒΛΙΟΚΡΙΣΙΕΣ</h1>
```

eacj article starts with an `<h1 class="_rubrika_ArticleScientific" lang="en-US">ΒΙΒΛΙΟΚΡΙΣΙΕΣ</h1>`



```xml
<h1 class="_rubrika_ArticleScientific" lang="en-US">ΒΙΒΛΙΟΚΡΙΣΙΕΣ</h1>

<h1 class="ArticleScientific_Title">
    <span class="_bold_italic">Jens-Uwe Franck,</span><i class="_italics"> </i>
    <b class="_bold">Marktordnung durch Haftung. Legitimation, Reichweite und Steuerung der Haftung auf Schadensersatz zur Durchsetzung marktordnenden Rechts, εκδ. Mohr Siebeck (Σειρά Jus Privatum), 2016, σσ. 710</b>.
</h1>
```




### Article Nomologia (31 in total in nov 2020  poinika issue)

All nomologia articles start with: a  `<p class="ArticleNomologia_NumberAndDate">`

- Nomologia has multiple "labeled" and "sublabeled" (optional) sections of nomologiawithin the file. 
- Labels & Sublabels and are part of the print magazine. They are also used to help editors correctly assign articles to the correct tree branch. Labels and sublabels  are NOT published to the DB.

for example in the 2020 november issue of poinika chronika we have 6 sections of nomologia articles

#### nomologia section 01 

```xml
<h1 class="_rubrika_ArticleNomologia" lang="en-US"><span class="_idGenBNMarker-1">[_rubrika_ArticleNomologia]</span><b class="_bold">ΝΟΜΟΛΟΓΙΑ ΑΡΕΙΟΥ ΠΑΓΟΥ</b></h1>
```


- section:  `<h1 class="_rubrika_ArticleNomologia` signifies the start of nomologia articles
- label title:`b class="_bold">ΝΟΜΟΛΟΓΙΑ ΑΡΕΙΟΥ ΠΑΓΟΥ</b></h1>` the bold text is the "label" of that section of nomologia
- sublabel: - 

#### nomologia section 02

```xml
<h1 class="_rubrika_ArticleNomologia" lang="en-US"><span class="_idGenBNMarker-1">[_rubrika_ArticleNomologia]</span><b class="_bold">ΝΟΜΟΛΟΓΙΑ ΕΦΕΤΕΙΩΝ</b></h1>
```
- section title:  `<h1 class="_rubrika_ArticleNomologia"`
- label: `<b class="_bold">ΝΟΜΟΛΟΓΙΑ ΕΦΕΤΕΙΩΝ</b>`
- sublabel: - 
#### nomologia section 03 
```xml
<h1 class="_rubrika_ArticleNomologia" lang="en-US"><span class="_idGenBNMarker-1">[_rubrika_ArticleNomologia]</span><b class="_bold">ΝΟΜΟΛΟΓΙΑ ΜΙΚΤΩΝ ΟΡΚΩΤΩΝ ΔΙΚΑΣΤΗΡΙΩΝ</b></h1>

<p class="ArticleNomologia_dikaiotiko"><b class="_bold">ΜΙΚΤΟ ΟΡΚΩΤΟ ΔΙΚΑΣΤΗΡΙΟ ΛΑΡΙΣΑΣ</b></p>
```

- section title:  `<h1 class="_rubrika_ArticleNomologia"`
- label: `<b class="_bold">ΝΟΜΟΛΟΓΙΑ ΕΦΕΤΕΙΩΝ</b>`
- sublabel:  `<p class="ArticleNomologia_dikaiotiko"><b class="_bold">ΜΙΚΤΟ ΟΡΚΩΤΟ ΔΙΚΑΣΤΗΡΙΟ ΛΑΡΙΣΑΣ</b></p>`

#### nomologia section 04

```xml
<h1 class="_rubrika_ArticleNomologia" lang="en-US"><span class="_idGenBNMarker-1">[_rubrika_ArticleNomologia]</span><b class="_bold">ΝΟΜΟΛΟΓΙΑ ΠΛΗΜΜΕΛΕΙΟΔΙΚΕΙΩΝ</b></h1>

<p class="ArticleNomologia_dikaiotiko"><b class="_bold">ΠΛΗΜΜΕΛΕΙΟΔΙΚΕΙΟ ΠΕΙΡΑΙΩΣ</b></p>

```

- section title:  `<h1 class="_rubrika_ArticleNomologia"`
- label: `<b class="_bold">ΝΟΜΟΛΟΓΙΑ ΠΛΗΜΜΕΛΕΙΟΔΙΚΕΙΩΝ</b>`
- sublabel:  `<p class="ArticleNomologia_dikaiotiko"><b class="_bold">ΠΛΗΜΜΕΛΕΙΟΔΙΚΕΙΟ ΠΕΙΡΑΙΩΣ</b></p>`

#### nomologia section 05

```xml
<h1 class="_rubrika_ArticleNomologia" lang="en-US"><span class="_idGenBNMarker-1">[_rubrika_ArticleNomologia]</span><b class="_bold">ΝΟΜΟΛΟΓΙΑ ΣΤΡΑΤΙΩΤΙΚΩΝ ΔΙΚΑΣΤΗΡΙΩΝ</b></h1>
			
<p class="ArticleNomologia_dikaiotiko"><b class="_bold">ΝΑΥΤΟΔΙΚΕΙΟ ΠΕΙΡΑΙΩΣ</b></p>
```

- section title:  `<h1 class="_rubrika_ArticleNomologia"`
- label: `<b class="_bold">ΝΟΜΟΛΟΓΙΑ ΣΤΡΑΤΙΩΤΙΚΩΝ ΔΙΚΑΣΤΗΡΙΩΝ</b>`
- sublabel:  `<p class="ArticleNomologia_dikaiotiko"><b class="_bold">ΝΑΥΤΟΔΙΚΕΙΟ ΠΕΙΡΑΙΩΣ</b></p>`
#### nomologia section 06

```xml
<h1 class="_rubrika_ArticleNomologia" lang="en-US"><span class="_idGenBNMarker-1">[_rubrika_ArticleNomologia]</span><b class="_bold">ΝΟΜΟΛΟΓΙΑ ΣΤΡΑΤΙΩΤΙΚΩΝ ΔΙΚΑΣΤΗΡΙΩΝ</b></h1>

<p class="ArticleNomologia_dikaiotiko"><b class="_bold">ΝΑΥΤΟΔΙΚΕΙΟ ΠΕΙΡΑΙΩΣ</b></p>
```

- section title:  `<h1 class="_rubrika_ArticleNomologia"`
- label: `<b class="_bold">ΝΟΜΟΛΟΓΙΑ ΣΤΡΑΤΙΩΤΙΚΩΝ ΔΙΚΑΣΤΗΡΙΩΝ</b>`
- sublabel:  `<p class="ArticleNomologia_dikaiotiko"><b class="_bold">ΝΑΥΤΟΔΙΚΕΙΟ ΠΕΙΡΑΙΩΣ</b></p>`