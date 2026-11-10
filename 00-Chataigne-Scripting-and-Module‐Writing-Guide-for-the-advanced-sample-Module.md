

This folder is a general developer guide to writing custom Chataigne modules and scripts. It aims to cover module structure, callbacks, host APIs, object APIs, runtime constraints, and practical authoring. The original source documents under `Documentation/` remain unchanged and contain copied reference detail and raw runtime observations.

The guide is based on a mixture of copied documentation, local experiments, and one pinned public source snapshot. It is not a guarantee of API availability for every Chataigne version. Where the source does not establish a type or behavior, the reference marks it as unspecified rather than guessing.

## Recommended reading order

https://github.com/Polofiziert/Advanced-Sample-Chataigne-module/wiki/01-Writing-Chataigne-Modules-%E2%80%90-The-Module-System
https://github.com/Polofiziert/Advanced-Sample-Chataigne-module/wiki/02-Chataigne-Script-API-Reference
https://github.com/Polofiziert/Advanced-Sample-Chataigne-module/wiki/03-Chataigne-Object-API-Reference
https://github.com/Polofiziert/Advanced-Sample-Chataigne-module/wiki/04-Script-Host-and-Utility-API-Reference
https://github.com/Polofiziert/Advanced-Sample-Chataigne-module/wiki/05-JUCE---Chataigne-JavaScript-Engine-Notes
https://github.com/Polofiziert/Advanced-Sample-Chataigne-module/wiki/06-Runtime-Observations-and-Object-Dumps

1. [01 Module System](./01-Writing-Chataigne-Modules-%E2%80%90-The-Module-System) — general module folder, `module.json`, data types, commands, scripts, and workflow.
2. [02 Script Api Reference](./02-Chataigne-Script-API-Reference) — script contexts, callback signatures, and protocol-specific `local` APIs.
3. [03 Object Api Reference](./03-Chataigne-Object-API-Reference) — Chataigne controllable, container, manager, automation, and command-link APIs.
4. [04 Script Host and Utility Api Reference](./04-Script-Host-and-Utility-API-Reference) — `script` and `util` methods registered in the checked public source.
5. [05 JUCE & Chataigne JavaScript-Engine Notes](./05-JUCE---Chataigne-JavaScript-Engine-Notes) — supported-runtime evidence and compatibility cautions.
6. [06 Runtime Observations and Object Dumps](./06-Runtime-Observations-and-Object-Dumps) — local object dumps, protocol-default observations, and unresolved crash triage; distinguish evidence from hypotheses.

## Source map

### Chataigne module and scripting references

- [Module creation and module.json reference](../Documentation/Chataign_Notion_Notes/Notion_MakingModules.md)
- [Module callbacks and protocol-specific `local` methods](../Documentation/Chataign_Notion_Notes/Notion_ModuleScripts.md)
- [General scripting API reference](../Documentation/Chataign_Notion_Notes/Notion_SciptingReference.md)
- [Local scripting quirks and runtime object dumps](../Documentation/Documentation.md)
- [JavaScript engine notes](../Documentation/JUCE/JavascriptEngine.md)
- [Current official Chataigne documentation entry point](https://benjamin.kuperberg.fr/chataigne/docs) (currently redirects to Notion; use this to check for updated references)
- [Chataigne public source repository](https://github.com/benkuper/Chataigne)
- [Pinned `juce_organicui` script wrapper](https://github.com/benkuper/juce_organicui/tree/faf9b5eccaec9e0cabf32bbf220496b2a1cd2ad3/script)
- [JUCE JavaScript interpreter header](https://github.com/benkuper/JUCE/blob/d8b1e81eca9bd52a2f0e0783f687f991fa084a7f/modules/juce_core/javascript/juce_Javascript.h)

### grandMA3-specific evidence

- [04_grandma3_osc_notes.md](./04_grandma3_osc_notes.md) and its source, [PamOSC input snapshot and complete executor table](../Documentation/PamOSC_Doc.md), are specific to this repository's grandMA3 module.

### Unrelated material

- [Documentation/AGENTS.md](../Documentation/AGENTS.md) is a large MCP/server and Chataigne build-notes document. It is not a Chataigne module scripting reference, so it is intentionally not folded into this guide.

## API reference format

API tables use a shared, JSDoc-inspired schema: **Method**, **Arguments and types**, **Returns**, **Description**, and **Example**. Optional arguments are marked `?`. Types are descriptive, not official Chataigne TypeScript declarations; unknown return types or behaviors are identified rather than silently inferred. Examples use the supported JavaScript subset and note when a Chataigne object must already exist.

This structure adapts [JSDoc's `@param` guidance](https://jsdoc.app/tags-param) (parameter name, type, optionality, description) and [`@returns` guidance](https://jsdoc.app/tags-returns) (return type and description). It also follows [Google's API reference guidance](https://developers.google.com/style/api-reference-comments) to describe every method and its parameters/return value, and to include examples.

## Accuracy and scope

The sources are not fully consistent about the JavaScript engine and supported language version. See [03_javascript_engine_constraints.md](./03_javascript_engine_constraints.md). Public source describes one pinned snapshot, not necessarily the installed Chataigne build. Verify runtime behavior and exact callback/API availability in the version being targeted.

This is the general Chataigne scripting/module guide; the grandMA3-specific information is intentionally limited to the case-study page and clearly identified local runtime observations. The sorted pages summarize rather than replace all original source text; no original source document was removed.

## Known coverage gaps

- The copied reference names Condition, Consequence, Mapping Filter, and Mapping Output scripts, but the available local source does not include complete context-specific callback/API signatures for all of them. The current official documentation entry point redirects to Notion, and the linked legacy GitBook pages could not be retrieved. Do not treat the module protocol API tables as covering those other script contexts.
- Public-source API types and return behavior are not specified for every method. Those cases are marked as unspecified rather than inferred.
- Protocol `local` methods and module-base behaviors can vary by Chataigne version. The guide captures the copied reference and the pinned public-source snapshot, not every release.
- The JUCE built-in inventory is a compatibility overview, not an exhaustive reference for every built-in method's overloads and edge cases.

