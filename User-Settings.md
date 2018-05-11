The user settings framework service allows reading and storing user-specific settings based on application key (id), setting name and a JSON data object. For example, the application framework Favorites repository uses the user settings service to store and read user favorites configuration and load it on the home page of the portal.
The diagram shows where the User Settings Service is located and how it is being accessed.

![](https://github.com/chrisjohn727/sample/blob/master/images/User%20settings%20diagram.png)

Example usage

Add an interface for the settings properties:
```
   export interface IHello6UserSettings {
       name: string;
       age: number;
   }
```

Add support for user settings to controller:
```
       constructor(
           private userSettings: Poseidon.IUserSettings) {
       }
```
To read:
```
            this.userSettings.get(this.ModuleID, 'UserSettings').then((res: IHello6UserSettings) => { alert("Name: " + res.name + " age: " + res.age); });
```
To set:
```
           var settings = {
               name: this.settings.name,
               age: this.settings.age
           }
           return this.userSettings.set(this.ModuleID, 'UserSettings', settings);
```

Add support for user’s personal settings in the controller.

Example controller:
```
module Hello_Typescript_6 {
   "use strict";
   export interface IHello6UserSettings {
       name: string;
       age: number;
   }
   export interface IHello_Typescript_6Controller {
       get(): void;
       set(favorites: IHello6UserSettings[]): ng.IPromise<any>;
   }
   class Hello_Typescript_6Controller implements IHello_Typescript_6Controller {
       private settings: IHello6UserSettings;
       private ModuleID: string = '8ce9ca53-402a-45c1-81ed-e909be122c02';
       constructor(
           private userSettings: Poseidon.IUserSettings) {
       }
       public get(): void {
           this.userSettings.get(this.ModuleID, 'UserSettings').then((res: IHello6UserSettings) => { alert("Name: " + res.name + " age: " + res.age); });
       }
       public set(): ng.IPromise<any> {
           alert("Saved");
           var settings = {
               name: this.settings.name,
               age: this.settings.age
           }
           return this.userSettings.set(this.ModuleID, 'UserSettings', settings);
       }
   }
   angular.module('Hello_Typescript_6').controller('Hello_Typescript_6Controller', Hello_Typescript_6Controller);
}
```
> NOTE ModuleId must be the applications GUID. This is found in e.g. the application manifest file.
