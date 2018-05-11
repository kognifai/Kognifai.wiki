### Module Definition Format
Modules are defined using a JSON format
``` typescript
{
 "name": "<unique module name>",
 "displayName": "<the name which will be displayed in the UI>",
 "id": "<module id - GUID>",
 "version": "<module version>",
 "isApplication": <boolean value>,  
 "dependencies": [ 
     { "dependencyName": "<dependency module name>", "version": "<dependency version>" }
 ],
 "root": "<virtual path to the module IIS applcation>",  
 "files": [
     <one or more .js or .css files to load as part of the module>
 ],
 "permissions": [
	  { "permissionId": "<  permission identifier>", "name": "<function name>" }
 ],

 “subviews”: [
    {
    “name”:  “<subview name>”,
    “resourceId”: <resource identifier>”,
    “parentResourceId”: <parent resource identifier”>,
    "grantablePermissions": [
        {
          "permissionId": "<permission identifier>",
          "name": "<permission name>"
        }
    ]
  }
]
}
```
> NOTE If isApplication is set to true then this module is a Poseidon Application. Otherwise it is a Poseidon library to be used as a dependency in Poseidon Application. For example you can wrap a UI library as Poseidon library and inject it into a Poseidon module that uses it. That is done by defining it as a dependency in the manifest file of the Poseidon application.

A sample Poseidon.Dashboards.Instruments.manifest.json
``` typescript
{
  "name": "ExportData",
  "displayName": "Export data",
  "id": "86dd86a1-0bf2-4af7-923c-0b8e1a7b1c1b",
  "parentId": "e38cec45-34ca-481c-8706-081cfdd2af44",
  "version": "5.4.0",
  "isApplication": true,
  "dependencies": [
    {
      "dependencyName": "Poseidon.Components",
      "version": "5.4.0"
    }
  ],
  "permissions": [
    {
      "permissionId": "4b6695be-2730-4f9e-a5c6-e2b8f51314cd",
      "name": "view"
    },
    {
      "permissionId": "6e1baf33-dd83-4367-85e3-b544a6f810ec",
      "name": "edit"
    },
    {
      "permissionId": "ABBEE0A9-FB01-40A7-8986-517F2C9BA1B7",
      "name": "remove"
    }
  ],
  "root": "ExportData/build/",
  "files": [
    "js/*.js",
    "styles/*.css"
  ],
  "subViews": [
    {
      "name": "Alarms and Events",
      "resourceId": "8D317EB2-149C-476F-B71E-735CE130CB54",
      "parentResourceId": "86dd86a1-0bf2-4af7-923c-0b8e1a7b1c1b", //{ "$ref": "#/id" }
      "grantablePermissions": [
        {
          "permissionId": "4b6695be-2730-4f9e-a5c6-e2b8f51314cd",
          "name": "view"
        },
        {
          "permissionId": "6e1baf33-dd83-4367-85e3-b544a6f810ec",
          "name": "edit"
        },
        {
          "permissionId": "ABBEE0A9-FB01-40A7-8986-517F2C9BA1B7",
          "name": "remove"
        }
      ]
    },
    {
      "name": "Time Series",
      "resourceId": "FADE8F78-A126-4D46-A578-C584AD1F4846",
      "parentResourceId": "86dd86a1-0bf2-4af7-923c-0b8e1a7b1c1b",
      "grantablePermissions": [
        {
          "permissionId": "4b6695be-2730-4f9e-a5c6-e2b8f51314cd",
          "name": "view"
        },
        {
          "permissionId": "6e1baf33-dd83-4367-85e3-b544a6f810ec",
          "name": "edit"
        },
        {
          "permissionId": "ABBEE0A9-FB01-40A7-8986-517F2C9BA1B7",
          "name": "remove"
        }
      ]
    }
  ]
}  
```