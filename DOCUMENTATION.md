## Documentation

You can see below the API reference of this module.

### `GitHubLabeller(labels, options, callback)` <sup><small><kbd>function</kbd></small></sup>

Adds the provided labels to specified repository or to all repositories from specified account.

#### Params
- **Array** `labels`: An array of objects like this:
- **Object** `options`: An object containing the following fields:

 - `repo` (String): A string like `"user/repository"` or `"user"`–in this case the labels will be created in all repositories
 - `source` (String): If provided, the tool will take the labels from this repository.
 - `remove` (Array): Names of labels to delete (if they exist) before adding the new ones. Use `GitHubLabeller.DEFAULT_LABELS` to delete the labels GitHub creates by default.
 - `token` (String): The GitHub token.
- **Function** `callback`: The callback function.

#### Return
- **EventEmitter** An event emitter you can use for listening for specific events:

 - `added` (owner, repo, label, err, data)–after a label was created
 - `removed` (owner, repo, label, err, data)–after a label was deleted

### `checkRepo(ev, gh, owner, repo, label, callback, remove)` <sup><small><kbd>function</kbd></small></sup>

Check the current labels, delete the ones which should be removed, then post or patch new ones.

#### Params
- **EventEmitter** `ev`: The event emitter instance.
- **GitHub** `gh`: The `gh.js` instance.
- **String** `owner`: The owner username.
- **String** `repo`: The repository name.
- **Object** `label`: The label object.
- **Function** `callback`: Callback function
- **Array** `remove`: The names of the labels to delete (optional).

#### Return
- **Request** The request object.

### `removeFromRepo(ev, gh, owner, repo, label, callback)` <sup><small><kbd>function</kbd></small></sup>

Deletes the provided labels.

#### Params
- **EventEmitter** `ev`: The event emitter instance.
- **GitHub** `gh`: The `gh.js` instance.
- **String** `owner`: The owner username.
- **String** `repo`: The repository name.
- **String|Array** `label`: The label name (or an array of names).
- **Function** `callback`: Callback function

#### Return
- **Request** The request object.

### `addToRepo(ev, gh, owner, repo, label, label, callback)` <sup><small><kbd>function</kbd></small></sup>

Creates a new label.

#### Params
- **EventEmitter** `ev`: The event emitter instance.
- **GitHub** `gh`: The `gh.js` instance.
- **String** `owner`: The owner username.
- **String** `repo`: The repository name.
- **Object** `label`: The label object.
- **Array** `label`: The list of current labels.
- **Function** `callback`: Callback function

#### Return
- **Request** The request object.

### DEFAULT_LABELS <sup><small><kbd>type</kbd></small></sup>

The names of the labels GitHub creates by default in new repositories.

