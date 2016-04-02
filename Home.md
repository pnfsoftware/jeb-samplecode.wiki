**This wiki page references all resources related to the development of JEB2 extensions (clients and plugins).**

Online javadoc: [Java documentation for JEB2 Application Programming Interfaces](https://www.pnfsoftware.com/jeb2/apidoc)

A zip archive of the API doc can also be found in your JEB2 software package (doc/apidoc.zip)

> WARNING: the JEB2 back-end APIs have not all been finalized yet. This code repository is for customers willing to experiment with the current early release of the API.

## Writing front-end extensions

### Client Scripts

Refer to this [blog post](https://www.pnfsoftware.com/blog/writing-jeb2-scripts-in-python/).

Sample scripts are available in [this repository](https://github.com/pnfsoftware/jeb2-samplecode/tree/master/scripts).

## Writing back-end plugins

### Parsers

JEB2 Parser Development Tutorial:
- Part 1: [Getting Started with Parsers](https://www.pnfsoftware.com/viewdoc?doc=jeb2-tutorial-plugin-1)
- Part 2: [Creating a Simple Parser](https://www.pnfsoftware.com/viewdoc?doc=jeb2-tutorial-plugin-2)
- Part 3: [Documents and Delegation](https://www.pnfsoftware.com/viewdoc?doc=jeb2-tutorial-plugin-3)
- Part 4: [Tables and Trees](https://www.pnfsoftware.com/viewdoc?doc=jeb2-tutorial-plugin-4)
- Part 5: [Development Tips](https://www.pnfsoftware.com/viewdoc?doc=jeb2-tutorial-plugin-5)
- Part 6: [Releasing a Plugin](https://www.pnfsoftware.com/viewdoc?doc=jeb2-tutorial-plugin-6)
- Part 7: [Interactivity](https://www.pnfsoftware.com/viewdoc?doc=jeb2-tutorial-plugin-7)
- Part 8: [Interactivity, Part 2](https://www.pnfsoftware.com/viewdoc?doc=jeb2-tutorial-plugin-8)
- Part 9: _Persistence (To be published)_

Other technical documents:
- [JEB2 Parsers / Delegation](https://docs.google.com/document/d/1f9-gXVNhRixKUr02YzB4dttVJIqZefsms-EOVmazLjU/pub)
- [JEB2 Parsers / MVC](https://docs.google.com/document/d/1PFCD1GgFrRgs-XqCGUyLcrGVenCPq8Ab7DPBaJodXeM/pub)
- [JEB2 Parsers / Positions](https://docs.google.com/document/d/19WDsGf2NbJmKLYC6iE7MT5P9nUJvAOLdGhPsuMeM104/pub)

### Engines Plugins

Skeleton for an engines plugin: [SamplesEnginesPlugin class](https://github.com/pnfsoftware/jeb2-samplecode/blob/master/src/com/pnf/plugintest/SampleEnginesPlugin.java)

*Documents to be published*

## Writing clients

Start with the [JEB2 Clients introduction guide](https://docs.google.com/document/d/1WB49DUmVlKX1qt9O3XyI3UZcXE4y_rTflbUqnAnKjWM/pub).

Skeleton for an automation/headless client: [AutoClient class](https://github.com/pnfsoftware/jeb2-samplecode/blob/master/src/com/pnf/jebauto/AutoClient.java)

## Architecture diagrams

[Slides](https://docs.google.com/presentation/d/1kU_ko8e8WlUH4dkXZguJ0Ke2ZfwUZV4JV01D7cChgIc/pub)

## Other resources

Please refer to our [website](https://www.pnfsoftware.com/resources).