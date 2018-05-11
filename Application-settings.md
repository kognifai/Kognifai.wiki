The application settings framework service allows reading and storing application-specific settings based on application key (id), setting name and a JSON data object. For example, the root framework application uses application settings service to read and store portal menu structure changes performed through the Menu Editor component.
This article provides an overview of the Application settings service operations with short examples of how they are used.

Example usage
Add an interface for the settings properties:
```
   export interface IHello6AppSettings {
       supportResponsible: string;
       maxNoOfUsers: number;
   }

```
Add support for user settings to controller:
```
       constructor(
           private applicationSettings: Poseidon.IApplicationSettings) {
       }
```
To read:
```
this.applicationSettings.get(this.ModuleID, 'AppSettings').then((res: IHello6AppSettings) => { alert("Support: " + res.supportResponsible + " Max: " + res.maxNoOfUsers); });
```
To set:
```
        var settingsCollection = {
               supportResponsible: this.applicationSettings.supportResponsible,
               maxNoOfUsers: this.applicationSettings.maxNoOfUsers
           }
           return this.applicationSettings.set(this.ModuleID, 'ApplicationSettings', settingsCollection);
```
Add support for application settings in the controller.

ModuleId must be the applications GUID. This is found in e.g. application manifest file.
Example controller:
```
module Hello_Typescript_6 {
   "use strict";
   export interface IHello6AppSettings {
       supportResponsible: string;
       maxNoOfUsers: number;
   }
   export interface IHello_Typescript_6Controller {
       getApplicationSettings(): void;
       setApplicationSettings(favorites: IHello6AppSettings[]): ng.IPromise<any>;
   }
   class Hello_Typescript_6Controller implements IHello_Typescript_6Controller {
       private myApplicationSettings: IHello6AppSettings;
       private ModuleID: string = '8ce9ca53-402a-45c1-81ed-e909be122c02';
       constructor(private applicationSettings: Poseidon.IApplicationSettings) { 
  }
       public getApplicationSettings(): void {
           this.userSettings.get(this.ModuleID, 'AppSettings').then((res: IHello6AppSettings) => { alert("Support: " + res.supportResponsible + " Max: " + res.maxNoOfUsers); });
       }
       public setApplicationSettings(): ng.IPromise<any> {
           alert("Saved");
           var settingsCollection = {
               supportResponsible: this.myApplicationSettings.supportResponsible,
               maxNoOfUsers: this.myApplicationSettings.maxNoOfUsers
           }
           return this.userSettings.set(this.ModuleID, 'AppSettings', settingsCollection);
       }
   }
   angular.module('Hello_Typescript_6').controller('Hello_Typescript_6Controller', Hello_Typescript_6Controller);
}
```