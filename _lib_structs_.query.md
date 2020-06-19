[@hp4k1h5/aqlquerybuilder.js](../README.md) › [Globals](../globals.md) › ["lib/structs"](../modules/_lib_structs_.md) › [query](_lib_structs_.query.md)

# Interface: query

## Hierarchy

* **query**

## Index

### Properties

* [collections](_lib_structs_.query.md#collections)
* [filters](_lib_structs_.query.md#optional-filters)
* [terms](_lib_structs_.query.md#terms)
* [view](_lib_structs_.query.md#view)

## Properties

###  collections

• **collections**: *[collection](_lib_structs_.collection.md)[]*

*Defined in [lib/structs.ts:9](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/lib/structs.ts#L9)*

the names of the collections indexed by @view to query

___

### `Optional` filters

• **filters**? : *[filter](_lib_structs_.filter.md)[]*

*Defined in [lib/structs.ts:17](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/lib/structs.ts#L17)*

a list of @filter interfaces

___

###  terms

• **terms**: *[term](_lib_structs_.term.md)[] | string*

*Defined in [lib/structs.ts:13](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/lib/structs.ts#L13)*

either an array of @term interfaces or a string to be parsed by @parseQuery

___

###  view

• **view**: *string*

*Defined in [lib/structs.ts:5](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/lib/structs.ts#L5)*

the name of the ArangoSearch view the query will be run against
