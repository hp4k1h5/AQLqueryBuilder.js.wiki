[@hp4k1h5/aqlquerybuilder.js](../README.md) › [Globals](../globals.md) › ["search"](_search_.md)

# Module: "search"

## Index

### Functions

* [buildOPS](_search_.md#buildops)
* [buildPhrase](_search_.md#buildphrase)
* [buildSearch](_search_.md#buildsearch)
* [buildTokens](_search_.md#buildtokens)

## Functions

###  buildOPS

▸ **buildOPS**(`collections`: [collection](../interfaces/_lib_structs_.collection.md)[], `terms`: [term](../interfaces/_lib_structs_.term.md)[], `op`: string): *any*

*Defined in [search.ts:40](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/search.ts#L40)*

**Parameters:**

Name | Type |
------ | ------ |
`collections` | [collection](../interfaces/_lib_structs_.collection.md)[] |
`terms` | [term](../interfaces/_lib_structs_.term.md)[] |
`op` | string |

**Returns:** *any*

___

###  buildPhrase

▸ **buildPhrase**(`phrase`: [term](../interfaces/_lib_structs_.term.md), `collections`: [collection](../interfaces/_lib_structs_.collection.md)[]): *any*

*Defined in [search.ts:65](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/search.ts#L65)*

**Parameters:**

Name | Type |
------ | ------ |
`phrase` | [term](../interfaces/_lib_structs_.term.md) |
`collections` | [collection](../interfaces/_lib_structs_.collection.md)[] |

**Returns:** *any*

___

###  buildSearch

▸ **buildSearch**(`query`: [query](../interfaces/_lib_structs_.query.md)): *any*

*Defined in [search.ts:6](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/search.ts#L6)*

**Parameters:**

Name | Type |
------ | ------ |
`query` | [query](../interfaces/_lib_structs_.query.md) |

**Returns:** *any*

___

###  buildTokens

▸ **buildTokens**(`tokens`: [term](../interfaces/_lib_structs_.term.md)[], `collections`: [collection](../interfaces/_lib_structs_.collection.md)[]): *any*

*Defined in [search.ts:71](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/search.ts#L71)*

**Parameters:**

Name | Type |
------ | ------ |
`tokens` | [term](../interfaces/_lib_structs_.term.md)[] |
`collections` | [collection](../interfaces/_lib_structs_.collection.md)[] |

**Returns:** *any*
