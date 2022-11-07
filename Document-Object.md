# Document Object Properties

All samples will use a variable called `doc` when calling properties being tested. You can set this variable as follows:

````
var allDocs = app.activeDocs;
var doc = allDocs[0]
````
You can then use this with various properties. This example uses several:

````
app.alert("You have " + allDocs.length + " document(s) open.\n"
   + "The first document is named: " + firstDoc.documentFileName + 
    ".\nIt has " + firstDoc.numPages + " pages in it.");
````


## alternatePresentations

## author
````
var allDocs = app.activeDocs;
var doc = allDocs[0];
doc.author = "pgSystemtTester";
app.alert("The Author is: " + doc.author)
````


## baseURL

## bookmarkRoot

## calculate

## collection

## creationDate

## creator

## dataObjects

## delay

## dirty

## disclosed

## docID

## documentFileName

## dynamicXFAForm

## external

## filesize

## hidden

## hostContainer

## icons

## info
Ability to access all document metadata. Not case sensitive

- Title
- Author
- Authors
- Subject
- Keywords
- Creator
- Producer
- CreationDate
- ModDate
- Trapped 

Many of these can be accessed independently.

`doc.title` would be the same as `doc.info.Title



## innerAppWindowRect

## innerDocWindowRect

## isModal

## keywords

## layout

## media

## metadata

## modDate

## mouseX

## mouseY

## noautocomplete

## numFields

## numPages

## numTemplates

## outerAppWindowRect

## outerDocWindowRect

## pageNum

## pageWindowRect

## path

## permStatusReady

## producer

## requiresFullSave

## securityHandler

## selectedAnnots

## sounds

## spellDictionaryOrder

## spellLanguageOrder

## subject

## templates

## title
````
var allDocs = app.activeDocs;
var doc = allDocs[0];
doc.title = "big title";
app.alert("First document Title Propertly is : " + doc.title)
````


## URL

## viewState

## xfa

## XFAForeground

## zoom

## zoomType