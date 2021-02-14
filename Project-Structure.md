Structure of the VS solution. This should include all the projects and the intended use of that project.

## Authentication API

- using OpenID

## Backend Management

- login via `Authentication`
- for creating / managing users, performing maintenance, etc
- usage stats / performance counters and measures

## Notes API: Abstractions

- login via `Authentication`
- for interacting with notes

## Notes API: File System

- implementation of interfaces in `Notes API: Abstractions`, notes stored in filesystem

## Notes API: DocumentDB

- implementation of interfaces in `Notes API: Abstractions`, notes stored in document database (e.g. Mongo)

## Web Interface

- login via `Authentication`
- main section is 'Notes'
- user profile area

## Apps

Other projects for native app implementations, which will need to include offline sync capabilities