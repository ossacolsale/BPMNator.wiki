# _BPMNator_ General features

BPMNator is **written with NodeJS in TypeScript**.

BPMNator is a sort of **surrogate of BPMN format, with restricted features, that uses a synthetic YAML syntax** instead of XML. That is, BPMNator can manage a subset of principals BPMN objects by YAML syntax.

Starting from YAML, BPMNator generates a **BPMN 2.0 standard format** file, **execution-ready** and **visual-modeling-ready** (with any BPMN visual editor).

This _transpilation_ occurs in two main ways:

1. By command line feature, in NodeJS with the **BPMNator CLI**
2. By coding, with the **BPMNator library** compatible with **NodeJS** (there's an official npm package) or simply with **Javascript** or **TypeScript**

# BPMN features

BPMNator supports a restricted number of BPMN objects. Most of these objects are full execution-ready while a small part of them need to be enriched in some particular fields from a visual editor before BPMN can be executed.

Here's the list of the supported BPMN objects:

* bpmn:process
* bpmn:startEvent
'bpmn:sequenceFlow' , 'bpmn:userTask' , 'bpmn:incoming' ,
'bpmn:outgoing' , 'bpmn:endEvent' , 'bpmn:exclusiveGateway' , 
'bpmn:subProcess' , 'bpmn:conditionExpression' , 'bpmn:parallelGateway',
'bpmn:task', 'bpmn:sendTask', 'bpmn:receiveTask', 'bpmn:manualTask',
'bpmn:businessRuleTask', 'bpmn:serviceTask', 'bpmn:scriptTask',
'bpmn:callActivity', 'bpmn:inclusiveGateway'

BPMNator supports only a single start event that conventionally precedes always the first activity appearing inside YAML file, under `activities:` tag.