Data context hierarchies are defined by data context items. The definitions of items extends definition of ITreeEntry, which facilitates an hierarchical structure of data context items. This interface is the base for other hierarchies in kognifai, like Navigation and property panel configuration nodes.

``` 
    //typescript
    export interface IDataContextItem extends ITreeEntry {
       expanded: boolean;
       identifier: string;
       type: string;
       source: IDataContextSource;
    }
```
An item has a unique identifier and a type. The type is used for selector filtering. It also has a boolean indicator of whether or not this item has been expanded, meaning whether or not the platform has retrieved it's structural children from the item's source. When data context items are registered into the data context service repository the source property must reference an instance of IDataContextSource that the service can use to retrieve the item's children. A data context source is domain specific and has one main responsibility, it should know how to expand a IDataContextItem that it has sourced.

```
    export interface IDataContextSource {
       expand(item: IDataContextItem): ng.IPromise<boolean>;
    }
```