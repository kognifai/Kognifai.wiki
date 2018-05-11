The concept of data context selection in Kognifai   application framework aims to be generic and domain agnostic. It should also support simultaneous data context structures and hierarchies from different systems and domains.  The end goal is for a user to specify and for the system to understand: "What you are looking at data in relation to." (e.g. which vessel, well, generator etc.)

Design is focused around the following axioms:

* Data contexts exist in hierarchies
* Selection of data contexts can also be done in a hierarchy

This allows you to have data hierarchies like this for vehicles: "Brand -> Type -> Model", and the possibility to make selections on any level. A root selection to select brand and type, then a child selection to choose models within that brand.

In the drilling and wells domain one common data hierarchy structure is: Well -> Wellbore -> Log -> Curve, where selection is usually done hierarchically from wellbore to curve. Select a well and a wellbore to inspect. Then selectors dependent on the wellbore selectors are used to select curves.

Data context browsing and selection has been developed purely as a client-side concern. Proxies to underlying domain specific asset and data structures must be created. As such structures can be enormous and it not feasible to load whole hierarchies into the client another focus has been that drilling down in structures should be performed asynchronously.

The current implementation was created as a minimum base to fulfil immediate requirements of a non-domain specific selection mechanism that could be extended.

#### Terms

The term context has a couple of meanings for related to kognifai data context.

"selection context" - The context you are selecting a item as active for. E.g. Setting a item "XXX" as the active "well". Setting "Toyota" as the active "car model". ("well" and "Toyota" are selection contexts).

"data context item" - An item that can be set active for a selection context. Exists in hierarchies and has a type, which is likely to relate to the "selection context" it can be set as active for.

#### Components

There are two main client side components:

* DataContextService - The data context item repository. Can contain multiple data context item hierarchies from different domains. The service also facilitate events for hooking on to when the active data context item for a selection context is changed.
* DataContextSelector - A client UI control to select the data context for given selection context. Binds to the data item repository from DataContextService and gives filtering possibilities to only show data context item of a given type. Selectors can be organized in a parent/child relationship when the selection from one selector should impact what is available from related selector.

In addition an adapter patterns exists for persisting the data context selection state, i.e. which data context item is selected for which selection context, so that it can be retrieved and set at application startup. This can be useful when storing the state with other settings (like display configuration settings) is not possible. Two adapters are implemented, LocalStorageAdapter, to store the state to local storage, and UserSettingsStorageAdapter to store the state as a kognifai user setting.
