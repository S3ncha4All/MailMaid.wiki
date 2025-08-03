# Implemented nouns
These are the nouns/commands that are currently implemented.

## request 
Contains all verbs for making requests:
* post
* get
* head
* put
* update
* options
* trace
* delete
All of the above commands also have a 'shortcut' and can also be called without its noun.

***
# Not implemented nouns
These are the nouns/commands that are currently planned, but not implemented yet.

## request
* template - Uses a template from a given collection and executes it

## init
(No further verbs) Initializes a workspace and maybe sets sane defaults for .gitignore

## history
Contains all verbs for handling history:
* list - Shows current history of requests (needs workspace)
* collect - Adds the specified historical request to a collection (making it a request template)

## env
Contains all verbs for handling environment:
* list - Show all available environments
* create - Creates a new environment
* set - Sets an existing variable or adds a new variable in/to a given environment
* remove - removes an existing variable from a given environment
* activate - Activates the given environment and deactivates all others

## collection
Contains all verbs for handling collections:
* list - List all available collections
* create - Creates a new empty collection in the current workspace
* import - Creates a new collection analog to a given API-Spec
* delete - Deletes a complete collection
* add - add a new request template to a collection
* remove - removes a request template from a collection
