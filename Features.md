# _BPMNator_ features introduction

BPMNator is **written with NodeJS in TypeScript**.

BPMNator is a sort of **surrogate of BPMN format, with restricted features, that uses a synthetic YAML syntax** instead of XML. That is, BPMNator can manage a subset of principals BPMN objects by YAML syntax.

Starting from YAML, BPMNator generates a **BPMN 2.0 standard format** file, **execution-ready** and **visual-modeling-ready** (with any BPMN visual editor).

This _transpilation_ occurs in two main ways:

1. By command line feature, in NodeJS with the **BPMNator CLI**
2. By coding, with the **BPMNator library** compatible with **NodeJS** (there's an official npm package) or simply with **Javascript** or **TypeScript**

# YAML features

BPMNator puntually **checks the syntax and the structure** of YAML file before tranforming it into BPMN.

That avoids most of the potential inconsistencies and errors the BPMN output file can present.

# BPMN features

BPMNator supports a restricted number of BPMN objects. Most of these objects are full execution-ready while a small part of them need to be enriched in some particular fields from a visual editor before BPMN can be executed.

Following the list of the BPMN objects for the moment supported.

## Events
* bpmn:startEvent
* bpmn:endEvent

## Tasks
* bpmn:userTask
* bpmn:subProcess
* bpmn:task
* bpmn:receiveTask
* bpmn:manualTask
* bpmn:sendTask *
* bpmn:scriptTask *
* bpmn:businessRuleTask *
* bpmn:serviceTask *
* bpmn:callActivity *

**Notice! Tasks marked with an " \* " are not execution-ready and need to be completed inside a visual editor**.

## Gateways
* bpmn:exclusiveGateway
* bpmn:inclusiveGateway
* bpmn:parallelGateway

## Expressions
* bpmn:conditionExpression
* bpmn:condition

## Intermediate events

* Intermediate Throw Event
* Conditional Intermediate Throw Event
* Compensate Intermediate Throw Event
* Signal Intermediate Throw Event *
* Signal Intermediate Catch Event *
* Link Intermediate Throw Event *
* Message Intermediate Throw Event *
* Message Intermediate Catch Event *
* Timer Intermediate Catch Event *
* Escalation Intermediate Throw Event *

**Notice! Intermediate events marked with an " \* " are not execution-ready and need to be completed inside a visual editor**

## Other limitations

BPMNator **supports only a single start event** that conventionally precedes always the first activity appearing inside YAML file, under `activities:` tag.