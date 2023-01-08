## Overview
This extension is compatible with the same Scala and Java versions as [Scala2Java](https://github.com/effiban/scala2java).  

When deploying this extension (see [guide](https://github.com/effiban/scala2java/wiki/Extensions#deploying-an-extension)), the extension version must be compatible with the **scala2java-core** version according to the compatibility matrix below, and with the following rules: 
- The major versions (first number) must match exactly
- The minor version (second number) of the core tool must be greater than or equal to the expected one
- The patch version (third number) does not matter (always compatible forwards and backwards).


The precisely-supported versions of [mockito-scala](https://github.com/mockito/mockito-scala) and [mockito-core](https://github.com/mockito/mockito) are given in the compatibility matrix below. However it is likely that the extension will correctly translate most earlier versions, as well as any later version as long as there are no breaking changes to the features supported by the extension.

## Compatibility Matrix

| Scala2Java Mockito Extension | Scala2Java Core | mockito-scala | mockito-core |  
| ---------------------------- | --------------- | ------------- | ------------ |
| 1.0.0, 1.0.1                 | 4.0.0           | 1.17.5        | 4.3.1        |



