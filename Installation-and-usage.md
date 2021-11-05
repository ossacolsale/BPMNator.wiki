# Installation

BPMNator is made with NodeJS and is written in TypeScript so you need to have both of them installed before you start.

There are two ways to install BPMNator. Via npm repository or cloning git repository e compiling the code.

## Way 1: install via npm

```BASH
# (optionally) init a new NodeJS project:
npm init
# just install bpmnator:
npm i bpmnator
```

## Way 2: install from git repository

```BASH
# clone repository:
git clone https://github.com/ossacolsale/bpmnator.git
# go to bpmnator directory:
cd bpmnator
# compile typescript code:
tsc
# you'll find compiled code inside "dist" folder
```

# Usage

Once installed, you need to create one YAML-BPMNator file. For example:

```YAML
name: Example process
activities:
    My first task:
        type: human
        goto: My second task
    My second task:
        type: manual
# and so on...

```

Then you can use BPMNator to parse and transform your YAML in a standard BPMN 2.0 file by two main ways described as follows.

## Usage via libray with NodeJS or JavaScript or TypeScript

You can call BPMNator from inside your JavaScript or TypeScript code:

```TYPESCRIPT
import { BPMNator } from 'bpmnator';

const bpmnator = new BPMNator();
```
If you use TypeScript, you can benefit the autocompletion and all the features of _.dt_ definitions.


## Usage via CLI

You can also use BPMNator, with some limitations, via command line.

If you used npm installation:

```BASH
# go inside "bpmnator" folder in one of two possible ways:
cd node_modules/bpmnator
# execute main file:
node dist/bin/bmpnator
```
If you used cloned git repository compilation

```BASH
# go inside "bpmnator" folder in one of two possible ways:
cd bpmnator
# execute main file:
node dist/bin/bmpnator
```

The CLI provides two modes.

### BPMN to stdout

```BASH
node  dist/bin/bpmnator  yaml_file_uri
```
With only one parameter (the complete uri of yaml file), BPMNator prints the BPMN content directly to standard output.

### BPMN to file

```BASH
node  dist/bin/bpmnator  yaml_file_uri  bpmn_file_uri
```
With two parameters (the complete uri of yaml input file and the complete uri of bpmn file to write), BPMNator saves BPMN content into the file you indicate.

