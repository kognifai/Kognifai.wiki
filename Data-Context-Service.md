The data context service keeps track of active data context items for selection contexts. It acts as an event emitter and will raise events when the active item for a context changes. It is also a repository for storing data context hierarchies of different types. It gives methods for relating selection contexts, this is used directly by the data context selection directive to relate parent/child related instances of the directive.

```
 export interface IDataContextService extends IEventEmitter {
       /**
        * root items
        */
       items: IDataContextItem[];
       /**
        * register root item
        * @param {IDataContextItem} item Data Context Item
        */
       register(item: IDataContextItem): void;
       /**
        * register dependency between context identifiers
        * when active on a parent context changes, child contexts will be cleared
        * @param {string} parentContext parent context identifier
        * @param {string} childContext child context identifier
        */
       registerRelationship(parentContext: string, childContext: string): void;
       /**
        * get active data context item for a given context
        * @param {string} contextIdentity Context
        * @returns {IDataContextItem} active data context, null if no active context is set
        */
       getActive(contextIdentity: string): IDataContextItem;
       /**
        * set active data context item for a context
        * @param {string} contextIdentity Context
        * @param {IDataContextItem} 
        */
       setActive(contextIdentity: string, item: IDataContextItem): void;
       /**
        * clear active data context item for a context
        * @param {string} contextIdentity Context
        */
       clearActive(contextIdentity: string): void;
       /**
        * get a definion of the current state for the supplied contexts
        * @param {string[]} contexts to get
        * @returns {IDataContextState} the state for supplied contexts. A hash-map of context name to full path of the active datacontext item for given context.
        */
       getCurrentState(contextIdentity?: string[]): IDataContextState; 
       /**
        * based on a definition of active state for a set of data contexts, perform steps to apply that state
        * @param {IDataContextState} state to use
        */
       setCurrentState(state: IDataContextState) : void; 
       /**
        * redefinition of inherited method "on" to allow specialized overloades
        */
       on(event: string, fn: Function, context?: any): EventEmitter;
       /**
        * on active data context changed
        */
        on(event: "active", fn: (context: string, item: IDataContextItem) => void, context?: any): EventEmitter;
```
The service has methods for getting and setting the current state. This will give the active data context item for all selection contexts that are set. It's worth to note that the method to set the state is "cumulative", it will not clear the active item of a state that is not supplied in the state object, but rather make sure that the active items for the specified contexts are set.