Wispha is a commandline tool for easily displaying project layout.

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

child1's node path is `/child1`, and child2's node path is `/child1/child2`. Root directory `My Project`'s node path is `/`.

Opposite to node path, a node can have os-related path, i.e. the path of this file or directory inside the OS's file syetem.

In a Wispha tree, we use node path to distinguish nodes from each other.