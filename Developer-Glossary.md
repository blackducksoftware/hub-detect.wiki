Important Detect Terms and Definitions

### Applicable
After a bom tool has determined if it is searchable, it must decide whether or not it is actually involved. A bom tool is generally considered applicable when it's specific files are present in a directory. For example NPM is applicable when a 'packages.json' is present in any given directory. 
### Bdio
Bdio or **B**lack **D**uck **I**nput **O**utput file is the final output of detect and each contains a code location and dependency graph in a jsonld format. These files may be uploaded to a Black Duck Hub for processing. 
### Bom
A bom or **B**ill **O**f **M**aterials is the primary output of detect. 
### Bom Tool
A bom tool produces one or more code locations. It is usually named for the package manager it supports such as Npm or Cocoapods.
### Code Location
A set of components (or bom) from one source, such as a directory or package manager. A code location consists of an external id and a dependency graph. Code location names must be unique.
### Context
A context represents everything a bom tool needs to do an extraction and for each extraction that will occur, a new context instance is created.
### Dependency
The object that describes a component. It is identified by an external id and contains optional additional data like name and version.
### Dependency Graph
A description of all dependencies and their relationship to each other. 
### External Id
The unique identifier of a component provided by some outside knowledge source such as a package manager or directory.
### Extractable
After a bom tool has determined if it applies (applicable was true), it must determine if it can actually run. A bom tool is generally considered extractable when it's command line utilities are present on the system. For example NPM is extractable when a 'node.cmd' and 'npm.cmd' exist in the system's path.
### Extractor
An extractor is the class that creates the code locations. It must be given it's completed context class and should have no internal state. 
### Inspector
An inspector is an external tool that we maintain that produces a dependency graph. It is typically used when the code to get the dependencies cannot be written in java or is too large to include by default and is instead downloaded when needed. 
### Nestable
A bom tool is nestable if it may apply in a child folder where a bom tool has already applied in a parent folder. Most bom tools are not nestable.
### Package Manager
A package manager produces one or more code locations and may recommend a single project name and version. 
### Searchable
A bom tool is considered searchable when it knows it should be considered by the bom tool searcher before the directory is even opened. For example, a bom tool that does not nest would not consider itself searchable if it has already applied in a parent directory. 
### Strategy
A strategy is a particular flow of a bom tool. Each strategy defines when it can be found (searchable), when it should be invoked (applicable), when all of it's dependencies are met (extractable) and how to extract it's dependencies (an extractor). A bom tool may have multiple strategies.

