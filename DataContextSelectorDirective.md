The data context selector UI component is implemented as an angular directive, giving a new html tag to use in templates where data context should be possible to select.

It has these attributes:

* type - This will filter the data context items bound to the selection component. If no parent is specified it will be populated with root elements of this type. If parent context is specified it will display data context elements of given type that exists of children of the active data context item set for the parent context.
* depth - How many levels of the hierarchy should the control initially show.
* labels - Labels for the different hierarchy levels. Comma separated. Will be run through translator.
* maxDepth - The max number of hierarchical levels should be possible to drill down. An active item for a selector context is set when a) no more children exists, b) selection depth equals current depth
* parent - The parent context (if any). If the active item in the parent context changes the selection of a child selector will be invalidated.
* id - Identifier for this selector. It will be the context used when the active item for the selector is set against the data context service. It's also the reference to use in the "parent" property of related selectors.

```
<selector-data-context class="selector-data-context" type="Folder" ng-attr-id="<a href="/mediawiki/index.php?title=Template:Vm.activeCurve.guid&action=edit&redlink=1" class="new" title="Template:Vm.activeCurve.guid (page does not exist)">Template:Vm.activeCurve.guid</a>" parent="WellboreSelector" depth="2" max-depth="2" labels="KOGT.SelectLog,KOGT.SelectCurve">
</selector-data-context>
```
The selector example above will generate this UI:
![](https://github.com/chrisjohn727/sample/blob/master/images/HKLD_AVG.png)

Usage and Examples

SiteCom Discovery Viewer example workflow:

* A specific SiteComDataContextService
* On application startup root level context (well's) are retrieved from SiteComDataContext service and pushed to the Platform DataContextService. The items will have their source specified as the SiteComDataContextService. When drilling down these items the DataContextService will ask the source of to get children and push it as children of the item.
* For the SiteCom application have an organization of data contexts in a hierarchy like this: Well -> WellBore -> Log -> Curve (A well can have many wellbores, a wellbore many logs, a log many curves).
Data context selection is done at the Well level for a display and curve level for widgets in that display. The selection of curve is then a child of selection of wellbore and should be invalidated if wellbore changes occurs. 
Usage

Example Controller
```
namespace PoseidonDemo {
   class DataContextExampleController {
       contextIdentity: string = 'demo-context-id';
       constructor(
           private dataContextService: Poseidon.IDataContextService
       ) {
           dataContextService.on("active", function (e: any)
           {
               alert(e.context + ' active item was changed to ' + e.item.identifier);
           });
       }
   }
   angular.module('PoseidonDemo')
       .controller('DataContextExampleController', DataContextExampleController);
}
```

Example html
```
<div>
   <selector-data-context type="demo-context-id" max-depth="1" id="demo-context-id"></selector-data-context>
</div>
```