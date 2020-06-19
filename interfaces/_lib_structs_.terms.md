[@hp4k1h5/aqlquerybuilder.js](../README.md) › [Globals](../globals.md) › ["lib/structs"](../modules/_lib_structs_.md) › [terms](_lib_structs_.terms.md)

# Interface: terms

**`terms`** are the basic boolean search logic terms applied to ArangoSearch
Views via the Arango Query Language (AQL).
Example: {
 ANDS: {anas:[], phrs: []},
}

## Hierarchy

* **terms**

## Index

### Properties

* [ANDS](_lib_structs_.terms.md#optional-ands)
* [NOTS](_lib_structs_.terms.md#optional-nots)
* [ORS](_lib_structs_.terms.md#optional-ors)

## Properties

### `Optional` ANDS

• **ANDS**? : *[term](_lib_structs_.term.md)[]*

*Defined in [lib/structs.ts:43](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/lib/structs.ts#L43)*

Mandatory terms and phrases. All results MUST INCLUDE these terms and
phrases.

___

### `Optional` NOTS

• **NOTS**? : *[term](_lib_structs_.term.md)[]*

*Defined in [lib/structs.ts:55](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/lib/structs.ts#L55)*

Search results MUST NOT INCLUDE these terms and phrases. If a result that
would otherwise have matched, contains one or more terms or phrases, it
will not be included in the result set.

___

### `Optional` ORS

• **ORS**? : *[term](_lib_structs_.term.md)[]*

*Defined in [lib/structs.ts:49](https://github.com/HP4k1h5/AQLqueryBuilder.js/blob/babf155/src/lib/structs.ts#L49)*

Optional terms and phrases. If there are ANDS or NOTS, these serve as
match score "boosters". If there are no ANDS or NOTS, ORS become required
in results.
