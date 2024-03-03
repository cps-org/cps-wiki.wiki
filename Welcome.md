# Welcome to the CPS wiki!

Hi! Thanks for your interest into the Common Package Specification (CPS). These documents are intended to supplement the specification itself with community-editable tutorials, guides, and other explanations.

<!--
This is where tutorials would go... when there is at least one tutorial.

It seems likely some sort of proof-of-concept CLI tooling and some sort of
initial environment (a container?) would be appropriate for setting up a basic tutorial.

## Tutorials

*Learn by doing!*

-->

## How-To Guides

_Specific steps to solve specific problems!_

### Cookbook

_How do I write a CPS file for a given type of project?_

#### Single Static Library

In a file called `fmt.cps`:

```json
{
  "name": "fmt",
  "description": "An open-source formatting library providing a fast and safe alternative to C stdio and C++ iostreams.",
  "license": "MIT",
  "version": "10.2.1",
  "default_components": [ "fmt" ],
  "components": {
    "fmt": {
      "type": "archive",
      "definitions": ["FMT_HEADER_ONLY=0"],
      "requires": [],
      "includes": "@prefix@/include",
      "location": "@prefix@/lib64/libfmt.a"
    }
  }
}
```

Note:

* The library would be of the `archive` type.
* The `location` is the location of the library binary file.
* The "header-only" preprocessor definition is explicitly disabled.

#### Single Shared Library

In a file called `fmt.cps`:

```json
{
  "name": "fmt",
  "description": "An open-source formatting library providing a fast and safe alternative to C stdio and C++ iostreams.",
  "license": "MIT",
  "version": "10.2.1",
  "default_components": [ "fmt" ],
  "components": {
    "fmt": {
      "type": "dylib",
      "definitions": ["FMT_HEADER_ONLY=0"],
      "requires": [],
      "includes": "@prefix@/include",
      "location": "@prefix@/lib64/libfmt.so"
    }
  }
}
```

Note:

* The library would be of the `dylib` type.
* The `location` is the location of the library to be linked in downstream projects.
* The "header-only" preprocessor definition is explicitly disabled.
* TODO: What about RUNPATH?

#### Single Header-Only Library

In a file called `fmt.cps`:

```json
{
  "name": "fmt",
  "description": "An open-source formatting library providing a fast and safe alternative to C stdio and C++ iostreams.",
  "license": "MIT",
  "version": "10.2.1",
  "default_components": [ "fmt" ],
  "components": {
    "fmt": {
      "type": "interface",
      "definitions": ["FMT_HEADER_ONLY=1"],
      "requires": [],
      "includes": "@prefix@/include",
    }
  }
}
```

Note:

* The library would be of the `interface` type.
* For this library, a different preprocessor definition for `FMT_HEADER_ONLY` is needed.
* There is no `location` field provided. 

#### Library Providing Both Shared and Static Options

In a file called `fmt.cps`:

```json
{
  "name": "fmt",
  "description": "An open-source formatting library providing a fast and safe alternative to C stdio and C++ iostreams.",
  "license": "MIT",
  "version": "10.2.1",
  "default_components": [ ":shared" ],
  "components": {
    "shared": {
      "type": "dylib",
      "definitions": ["FMT_HEADER_ONLY=0"],
      "requires": [],
      "includes": "@prefix@/include",
      "location": "@prefix@/lib64/libfmt.so"
    },
    "static": {
      "type": "archive",
      "definitions": ["FMT_HEADER_ONLY=0"],
      "requires": [],
      "includes": "@prefix@/include",
      "location": "@prefix@/lib64/libfmt.a"
    }
  }
}
```

Note:

* There are two "components", one for the static version of the library and one for the shared version.
* The shared version of the library is the default version in this arrangement, but it's possible to specify otherwise.
* See the simple static and shared examples for notes on specific fields.
* TODO: What about RUNPATH?
* TODO: Do the static and shared versions conflict?

<!--

#### Project with One Public Library and Some Hidden Libraries

By "hidden", we mean users of this project will not directly reference the "hidden" libraries. Various build tools, especially linkers, will need to understand those implementation details to serve their functions.

In a file called `krb5.cps`:

```json
TODO
```

***

-->

## Explanations

*Concepts, context, and other ways to grow understanding.*

See the CppCon 2023 talk called [Libraries: A First Step Toward Standard C++ Dependency Management](https://www.youtube.com/watch?v=IwuBZpLUq8Q) by Bill Hoffman and Bret Brown to understand the motivation and goals for CPS.
***

## Reference Documentation

*Facts, specifics, and other information*

Reference documentation for CPS is maintained in [the CPS specification](https://cps-org.github.io/cps/). Since precision and review are important to maintaining a specification, those documents are maintained using a more structured pull request workflow. Please use PRs and issues on [the CPS repo itself](https://github.com/cps-org/cps) to contribute to the CPS specification.

***

## Contributors' Guide

It can be challenging to write documentation that serves all purposes for all readers. The documentation for CPS is instead structured into [the documentation system described by Divio](https://documentation.divio.com/). It's expected that approach will be more approachable both for readers and for contributors to the documentation. If you have ideas, questions, or concerns, please [open an issue on this repo](https://github.com/cps-org/cps-wiki/issues) describing what you expected and what happened instead.