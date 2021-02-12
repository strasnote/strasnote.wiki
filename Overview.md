Just some quick notes, we can sort out a better overview/description of the project at some point.

## Installation/setup options
* Basic setup - store notes on file system, tags and metadata at the bottom of the file, no database required. No encryption.
* Advanced setup - store notes, tags and metadata in a database. Encryption will be included. Database required. This is the setup we would use if offering as a service. The user would be able to export their notes, which would dump a zip full of the md files with metadata and tags at the bottom of each file.

## Encryption
* Each note will have its own encryption key, which is encrypted by the owning user's password