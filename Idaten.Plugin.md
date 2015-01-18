This is available in the core `idaten` package. The following documentation lists the members on the `Idaten.Plugin` type which may be overridden in subtypes.

In the below documentation, the following terms are referred to:

* `kvtSequence` refers to an `Array<KVT>`, where `KVT` is `Array<Idaten.Key, Object`
* `kvtkSequence` refers to an `Array<KVTK>`, where `KVTK` is `Array<Idaten.Key, Object, Idaten.Key>`

---

`.afterDestroy(objects)`

This member is called once objects selected for removal from the store have been removed. 

* `objects` is an `Array<Object>`, items that were removed from the store
 
---

`.afterSave(kvtkSequence)`

This member is called once objects selected for save have been saved.

* `kvtkSequence` are items that were saved into the store, where the additional key is the `Idaten.Key` that was replace with the first.

---

`.beforeDestroy(kvtSequence) => kvtSequence?`

This member is called before objects are to be removed from the store. For some plugins it may be an opportunity to exclude or add items to the sequence before removal proper. If plugin does not want to modify `kvtSequence` then it does not need to return it. 