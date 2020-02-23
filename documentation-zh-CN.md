Wispha是一个可以轻松展示项目结构布局的命令行工具。

在指南的开头，将介绍一些名词约定。

# 名词约定

## Wispha结点

一个Wispha结点代表一个项目中的一个文件或者目录。在JSON文件中，一个Wispha结点是一个对象。

一个Wispha结点可以进一步分为__直接结点__或__链接结点__。

### 直接结点

一个直接结点包含了一个文件或目录的信息，同时也可以包含该目录下其他文件的信息。

### 链接结点

一个链接结点不包含一个文件或目录的信息。它用于链接别的包含信息的JSON文件。

## Wispha树

一个Wispha树由Wispha结点组成。

## 结点路径

在Wispha树中一个结点的路径。其使用Unix风格的路径分隔符，同时必须为绝对路径。

例如，在如下的项目布局中

```
My Project
├── child1
│   └── child2
└── child3
```

`child1`的结点路径为`/child1`, `child2`的结点路径为`/child1/child2`. 根目录`My Project`的结点路径为`/`.

除了结点路径，一个结点还可以有OS路径，即在操作系统的文件系统中该结点对应的文件或目录的路径。

在Wispha树中，我们使用结点路径来区分不同的结点。

# 如何编写JSON文件

Wispha使用JSON文件来存储结点信息。

对于Wispha使用的JSON文件，顶层必须是object. 对于每一个对象，除了`children`以外每个键的值必须是string. 而`children`键，其对应的值则是由符合相同规则的对象组成的列表。

有些键的名称是保留名，不能被用在JSON文件中，包括：`path`, `parent`和`record_file`. 您可以在JSON文件中添加除了保留名以外的任意键。

正如上文所说，每一个对象代表了一个Wispha结点。在JSON文件中，每一个非顶层文件都必须有一个`name`键，其对应的是该结点的名称。对于链接结点，还必须有`type`键，其值应为`Link`. 同时，还应有`target`键，其值为该结点链接的JSON文件的路径（该路径可以是绝对路径，或相对于当前JSON文件的路径。同时，__请不要造成循环__）。对于直接结点，其可以包含一个值为`Direct`的`type`键，该键是可选的。

# Wispha是如何工作的

在处理一个JSON文件时，Wispha将每个对象视作一个Wispha结点。对于顶层对象，如果该JSON文件是根JSON文件，即在命令行中给出，Wispha将把命令行中给出的`project-name`给该结点，如果该JSON文件是由别的链接结点给出，Wispha将那个链接结点的名字给该结点。由此，每个结点都应该有一个名字了。于是Wispha将由每个结点的名字构造其结点路径，根结点为`/`. 如果根结点有一个字结点`child1`, 那么子结点的结点路径为`/child1`.

然后，Wispha将检查每个结点的`type`键。如果对应的值为`Direct`, 或`type`键不存在，则Wispha将把该结点看作直接结点；如果对应的值为`Link`, 则Wispha将把该结点看作链接结点。

对于直接结点，除了`name`, `type`, `children`和保留名以外的其他所有键都将被加入该结点的性质中，可以之后在交互模式中查询。

对于链接结点，Wispha在需要的时候会解析它。首先，Wispha会找到该链接结点`target`键对应的JSON文件，然后将其处理为结点。然后，Wispha将会把该链接结点替换为新的结点，即在Wispha树中，将链接结点对应的结点路径更新为新结点的结点路径。

Wispha在解析结点时使用了lazy策略，即在给定的深度(depth)内，Wispha确保每个结点及它的祖先结点都是直接结点，但对于其他结点，Wispha将不会解析它们。但是请确保链接结点的`target`不会造成一个循环，因为Wispha在解析时不会检查循环。

# 命令行用法

在本节中，我们假定可执行文件`wispha`在路径中。

目前，`wispha`拥有两个子命令：`layout`和`interact`.

## `wispha layout`

该子命令将直接展示项目布局。

该子命令接受如下flag/option:

* `-f, --file <file>`<br/>该项目根JSON文件的路径。默认为`LOOKME.json`
* `-n, --project-name <project-name>`<br/>该项目的名称，被用于顶层目录的名称。默认为`.`
* `-l, --layout <layout>`<br/>布局模板的名称。目前可以是`plain`, `line`或`triangle`. 默认为`line`
* `-p, --path <path>`<br/>展示在布局顶层的结点的结点路径。默认为`/`
* `-d, --depth <depth>`<br/>项目布局深度。默认为3
* `-k, --keys <keys>...`<br/>用于展示的键组成的列表。默认为空列表。<br />如果一个结点没有某些键，那么就不展示这些键
* `-h, --hide-key`<br/>如果`keys`只有一个元素，那么是否展示该键的名称。默认为false

## `wispha interact`

进入交互模式。

在交互模式中，Wispha在解析结点时维护了一个结点缓存。因此如果想要相对不同结点展示同一个项目布局多次，交互模式会更快。

除此之外，交互模式还可以通过`get`子命令获得更多信息。

该子命令接受如下flag/option:

* `-f, --file <file>`<br/>该项目根JSON文件的路径。默认为`LOOKME.json`
* `-n, --project-name <project-name>`<br/>该项目的名称，被用于顶层目录的名称。默认为`.`

然后我们会进入交互模式。

在交互模式中，我们有如下几个子命令：

### `(wispha) layout`

展示一个项目布局。

该子命令接受如下flag/option:

* `-l, --layout <layout>`<br/>布局模板的名称。目前可以是`plain`, `line`或`triangle`. 默认为`line`
* `-p, --path <path>`<br/>展示在布局顶层的结点的结点路径。默认为`/`
* `-d, --depth <depth>`<br/>项目布局深度。默认为3
* `-k, --keys <keys>...`<br/>用于展示的键组成的列表。默认为空列表。<br />如果一个结点没有某些键，那么就不展示这些键
* `-h, --hide-key`<br/>如果`keys`只有一个元素，那么是否展示该键的名称。默认为false

### `(wispha) get`

得到一个结点的一个键的值。

该子命令接受如下flag/option:

* `-k, --key <key>`<br />用于展示的键。<br />该键可以为JSON文件中记录的普通的键，也可以是一些特殊键：
    * `path`<br />该结点的OS路径
    * `children`<br />该结点的子结点的结点路径组成的列表
    * `parent`<br />该结点的父结点的结点路径
    * `record_file`<br />记录该结点的JSON文件的路径
* `-p, --path <path>`<br />该结点的结点路径

### `(wispha) refresh`

刷新结点缓存，只保留在交互模式中传入的根JSON文件中的结点。

### `(wispha) quit`

退出交互模式。