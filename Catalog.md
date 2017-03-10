**Catalog(baseDir)**

The Dat Library will have one catalog, which aggregates many dats. The constructor sets up this catalog in the `baseDir` directory and initiates a database connection. This database essentially acts as a quick and convenient view into the various dats, so that most of the time the Catalog is returning information from the database, rather than the dats directly.

## Initializing catalog/ importing dats

**initDatabase()**

Initializes the database. Will create the tables if they don't exist. Returns a promise. 

Note: This should be run immediately before anything else to ensure that the tables do exist, but really it only needs to be run once. If it were possible to have constructors return promises then I would have put it in the constructor, but because they can't it is broken out and now needs to be run like below. Maybe cli.js `initCatalog` should actually be a catalog export? 

`
const catalog = new Catalog(dataDir);
catalog.initDatabase().then(...)
`

**discoverDats()**

Looks inside the `dataDir` specified in the configuration and sees if there are dat folders contained there. It attempts to load every folder it finds as a dat by calling `importDat` on it. This should be run on startup (after initializing the database) as the usual way to resume.

**importDat(opts)**

This does not import any old folder and make it into a dat - rather, it takes a folder that already is a dat and imports it into the catalog. (Perhaps this is already a source of confusion?) When importing a dat into the catalog it:
1. Creates a new DatWrapper object and then attempts a network connection
2. Calls `registerDat` to make sure the database accurately reflects this dat and to add it to the lookup array of dats
3. Asks for a list of dat contents, which are then added into the database

The opts will be passed on to dat-node, so you can [see there](https://github.com/datproject/dat-node#datdirdrive-opts-cb) what is possible. 

Usually, `importDat` is only called from within `discoverDats` but it can be called directly to import a dat on the network by its key:

`
    c.importDat({
      key: <dat-key>,
      name: <a nice name>,
      sparse: true 
    })
`

(Note: The database contains a table listing dats, but the only time a row will be deleted is in `registerDat`, when it is found and about to be re-added. Presumably, if the dat is no longer around then it should not be in the database anymore, but where will it be deleted? Perhaps after discovery? Also, adding a new folder... what should that be called?)

**registerDat(DatWriter)**

When a dat is added to the catalog it is registered in two ways. (1) is a row in the database and (2) is in the `this.dats` array of the catalog (key is the dat key and the DatWriter object is the value). This should only be called from `importDat`.

**addDatToDb(dat, name, dir)**
**removeDatFromDb(datKey)**

These are maintenance functions for keeping track of dats in the database, only called from `registerDat`

**clearDatEntries(datKey)**

Before adding the entries in a dat, they will be cleared out of the database so that we know we have a current listing on startup.

**importDatEntry(dat, entry)**

Using the listing of a dat's entries, import it into the catalog. Usually only called during the usual import process.

## Using the catalog

**pathToDat(datKey)**

Where is the dat (what local directory) for a particular key?

**checkout(author, title, datKey)**

Downloads the folder at dat/author/title. This is possible/ necessary because dats are "sparse" on creation.

Note: Should there be an option when importing a new dat by key to also select whether you want to download the whole thing or not?

**search(query)**

Looks for a string in the catalog.

**getAuthors()**

A list of all authors

**getTitlesForAuthor(author)**

All the titles by a particular author

**getDatsWithTitle(author, title)**

Which dats have this particular author/title combination? It doesn't guarantee that it is the same item, but it probably is.

**getFiles(author, title, [dat], [file])**

Get all of the files for an author/title.
Optionally specify only one dat to get files for.
Optionally specify a filename to look for, eg: `metadata.opf`. (Note: perhaps this could allow for looking for all pdfs)  

**getDats()**

Gets all dats stored in the database

**getOpf(author, title, [dat])**

Gets the first metadata file it can find for a particular author/title. Optionally specify metadata from one particular dat. 