The application framework provides a Tools menu available in all applications on the right-hand side of the web portal. Depending on the current context, the Tools menu provides access to available application functionalities. It is opened by clicking the Tools symbol. The following article describes the necessary steps for adding or editing functionalities in the Tools menu providing examples using   Typescript.

### Adding Tools menu items
Each application can define one or more menu items to be provided its tools menu. Menu items may be grouped as sub items if they are similar. Items can be added using either Javascript or TypeScript as described in the following sections of the article.

#### Using TypeScript
In order to add an item to the tool menu using TypeScript the following operations must be performed:
In .html file(s), add
including the controller:
```
<div ng-controller="Hello_Typescript_6Controller">
```
Add controller file:
```
module Hello_Typescript_6 {
   "use strict";
   export class Hello_Typescript_6Controller {
       constructor() {
       }
   }
   angular.module('Hello_Typescript_6')
          .controller('Hello_Typescript_6Controller', Hello_Typescript_6Controller);
}
```
Add usage toolsMenuService to the controller:
```
module Hello_Typescript_6 {
   "use strict";
   export class Hello_Typescript_6Controller {
       constructor(private toolsMenuService: Poseidon.IToolsMenuService) {
           this.createMenuItems();
       }
       private createMenuItems() {
           this.toolsMenuService.clear();
           this.toolsMenuService.items.push({
               icon: null,
               label: 'Detailed Search',
               onSelected: () => alert('I was clicked.')
           });
       }
   }
   angular.module('Hello_Typescript_6')
          .controller('Hello_Typescript_6Controller', Hello_Typescript_6Controller);
}
```