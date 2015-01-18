This is available in the core `idaten` package. The following documentation lists the members on the `Idaten.Plugin` type which may be overridden in subtypes.

---

`.afterDestroy(objects)`

This member is called once objects selected for removal from the store have been removed. 

* `objects` is an `Array<Object>`, items that were removed from the store
 
---

`.afterSave(kvtSequence)`

This member is called once objects selected for save have been saved.

* `kvtSequence` is an `Array<KVT>`, items that were saved into the store

where `KVT` is `Array<Idaten.Key, Object>`