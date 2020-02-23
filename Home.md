Wispha is a commandline tool for easily displaying project layout.

Other versions:

* [简体中文](documentation-zh-CN.md)

To start our documentation, let's introduce some terms.

# Terminology

## Wispha node

A Wispha node represents a file or a directory in a project. In JSON file, a Wispha node is an object.

A Wispha node can be further classified into a __direct node__ or a __link node__.

### Direct node

A direct node contains information of a file or a directory, and can also contains information of files inside this directory.

### Link node

A link node doesn't contains information of a file or a directory. It can be used to link another JSON file containing information.

## Wispha tree

A Wispha tree is made up of Wispha nodes.

## Node path

The path of a node inside a Wispha tree. It uses unix style path separator and must be absolute.

For example, in the following project layout,

```
My Project
├── child1
│   └── child2
└── child3
```

`child1`'s node path is `/child1`, and `child2`'s node path is `/child1/child2`. Root directory `My Project`'s node path is `/`.

Opposite to node path, a node can have os-related path, i.e. the path of this file or directory inside the OS's file syetem.

In a Wispha tree, we use node path to distinguish nodes from each other.

# How to write JSON files

Wispha uses JSON files to store nodes information.

For JSON files to be used by Wispha, top level must be of object value. For each object, each key's value must be of string value except `children` key, whose value must be a list containing objects obeying the same rules.

Some keys are preserved, which can't be used in JSON file, including `path`, `parent` and `record_file`. You can add any key to the object in JSON file except preserved keys.

As mentioned above, each object represents a Wispha node. In JSON file, each non-top-level object should have a `name` key, which represents this node's name. For a link node, there also must be a `type` key with value `Link`, and a `target` key with the target JSON file's path as value (this path could be absolute or relative to the current JSON file, and __YOU SHALL NEVER MAKE A LOOP__). For a direct node, it could also have a `type` key with value `Direct`, but this key is optional.

# How does Wispha work

To process a JSON file, Wispha treat each object as a node. For the top level object, if this JSON file is given as a root JSON file, namely passed in the commandline, Wispha gives `project-name` passed in commandline to it. If this JSON file is from another link node's target, Wispha gives that link node's name to this object. Since each nodes should have a name then, Wispha will construct each node's node path from their name, with root node's node path as `/`. If root node has a child with name `child1`, its node path is `/child1`.

Then, Wispha will look at each object's `type` key. If `type` is `Direct`, or `type` key is not presented, Wispha will treat this object as a direct node; if `type` is `Link`, Wispha will treat this object as a link node.

For a direct node, all other keys except `name`, `type`, `children` and preseved keys will be added to its properties, which can be queried in interact mode.

For a link node, Wispha needs to resolve it when necessary. First Wispha will find the JSON file at this link node's `target`, then process it as another node. Then, Wispha will replace this link node with that node, i.e. in Wispha tree, replace the node that corresponding to the given node path with that new node.

Wispha uses lazy mode to resolve nodes, which means in the given depth, Wispha make sure each node and its ancestors are direct nodes, but for other nodes, Wispha will not resolve until they are mentioned. But make sure that the link node's target shall not create a loop, since Wispha does not take a loop detection when resolving.

# Commandline usage

In this section, we assume that binary `wispha` is in path.

For now, `wispha` has two subcommands: `layout` and `interact`.

## `wispha layout`

This subcommand will directly display the project layout.

This subcommand takes the following flags/options:

* `-f, --file <file>`<br/>File path for the project's root JSON file. `LOOKME.json` By default
* `-n, --project-name <project-name>`<br/>Name for the project, used for the name of top directory. "." by default
* `-l, --layout <layout>`<br/>Name for layout template. For now, it's "plain", "line" or "triangle". "line" by default
* `-p, --path <path>`<br/>Node path for the node to be displayed at top level. "/" by default
* `-d, --depth <depth>`<br/>Project layout depth. 3 by default
* `-k, --keys <keys>...`<br/>List of keys to be displayed. Empty list by default.<br />If a node doesn't have certein keys, Wispha just doesn't display the keys
* `-h, --hide-key`<br/>If keys only have one element, whether to hide key's name. false by default

## `wispha interact`

Enter the interact mode.

In interact mode, Wispha keeps a nodes cache when resolving link nodes. So if you want to display project layout from different nodes multiple times, interact mode is much faster.

Beyond that, interact mode also provides more information via `get` subcommand.

This subcommand takes the following flags/options:

* `-f, --file <file>`<br/>File path for the project's root JSON file. `LOOKME.json` by default
* `-n, --project-name <project-name>`<br/>Name for the project, used for the name of top directory. "." by default

Then we will enter a interact mode.

In interact mode, we have the following subcommands:

### `(wispha) layout`

Display a project layout.

This subcommand takes the following flags/options:

* `-l, --layout <layout>`<br/>Name for layout template. For now, it's "plain", "line" or "triangle". "line" by default
* `-p, --path <path>`<br/>Node path for the node to be displayed at top level. "/" by default
* `-d, --depth <depth>`<br/>Project layout depth. 3 by default
* `-k, --keys <keys>...`<br/>List of keys to be displayed. Empty list by default.<br />If a node doesn't have certein keys, Wispha just doesn't display it
* `-h, --hide-key`<br/>If keys only have one element, whether to hide key's name. false by default

### `(wispha) get`

Get a key for a node.

This subcommand takes the following flags/options:

* `-k, --key <key>`<br />The key to display.<br/>It can be normal keys that recorded in the JSON file, or can be some special keys:
    * `path`<br />The os-related absolute path of this node
    * `children`<br />A list of node path of children of this node
    * `parent`<br />Node path of parent of this node
    * `record_file`<br />Path of JSON file recording this node
* `-p, --path <path>`<br />Node path for the node

### `(wispha) refresh`

Refresh nodes cache, and only keeps the nodes recording in the root JSON file given in the interact mode.

### `(wispha) quit`

Quit the interact mode.