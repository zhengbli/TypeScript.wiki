# Salsa

Salsa is the code name for the effort to add JavaScript support to the TypeScript compiler and language service. The goal is to have the TypeScript language service replace the existing JavaScript language services across Visual Studio, VS Code, and other editors we support.
This fork is intended to serve as centralized location for Salsa getting started info, feedback and bug reporting, and general documentation.

## Dogfooding In VS Code ##

1. Download and unzip ```salsa_vscode_dogfood.zip``` from ```\\cpvsbuild\Drops\TypeScript\Salsa```
2. Run the ```[unzipped path]\scripts\code``` script to open a test instance of VS Code that includes Salsa
3. Use VS Code as you would


## Automatic Typing Acquisition
### Overview
The new language service requires TypeScript definition (.d.ts) files to power IntelliSense when types can’t be inferred by the TypeScript compiler. 
For external libraries, most of these .d.ts files can be found in the GitHub repository [Definitely Typed](https://github.com/DefinitelyTyped/DefinitelyTyped). 
Fetching them manually can be tedious, so we created a new feature that infers external library dependencies for your project and then automatically downloads the corresponding TypeScript definition files to enhance IntelliSense for those libraries. 

For example, if you have the dependency "jquery" in your `package.json`, the feature will download the "jquery.d.ts" to `[Your project root]\typings` folder, and use it to enhance IntelliSense during your editing session. 
Note that the feature will also create a `tsd.json` file at your project root path as a registry for acquired typing files, so that next time the downloaded `jquery.d.ts` can be used directly without downloading.

To enable this feature:
a. Create a `tsconfig.json` or `jsconfig.json` file that defines your project. 
The schema of `tsconfig.json` and `jsconfig.json` is the same, which can be found [here](https://github.com/Microsoft/typescript/wiki/tsconfig.json).
If a `tsconfig.json` file is used, make sure to set the `allowJs` compiler option to `true`, otherwise no `.js` files will be included in the project.
The config file might look like this:
```json
    {
        "compilerOptions": {
            "allowJs": true
        },
        "exclude": [
            "typings",
            "node_modules"
        ],
        "typingOptions": {
            "enableAutoDiscovery": true
        }
    }
```
b. Open a `.js` file in VS Code, and you will see a `typings` folder being created with downloaded `.d.ts` files in it.

### Customize the typing experience
There are several typing options available to decide what typing files to use:
- `enableAutoDiscovery`: a boolean value deciding to automatically infer typing information or not. 
If set to `true`, the language service would look for typing information from the following sources:
    - `dependencies` property in common config files in project root level. 
      For example, `package.json` and `bower.json`.
    - installed node packages in `node_modules` folder, if there is any.
    - `.d.ts` files came with installed node module.
    - loose JavaScript files that has the name of common libraries. 
      If the project contains a file named `jquery.js`, the `jquery` typing files will be downloaded.

- `include`: an array of library names whose typing files are needed, regardless of the inferring process.
A sample value looks like: `["jquery", "commander"]`.
This can fix the case when auto discovery fails to discover the typing information needed for the project.

- `exclude`: an array of library names that should not be used, regardless of the inferring process.
If a library name is put in this array, the corresponding `.d.ts` files wouldn't be used during editing session, even if they were already downloaded in the `typings` folder.
This can fix the case when auto discovery falsely used wrong typing information for the project.

### Common source of issues
As `node_modules` normally contains thousands of JavaScript files, a common source of issues we notices is when the files in `node_modules` are implicitly included in the project as source files. 
This could happen when the `tsconfig.json` or `jsconfig.json` doesn't have a explicit `files` array, and the `node_modules` folder is missing from the top level `exclude` folder list (not the `exclude` library name list in `typingOptions`).
To avoid the issue, make sure to add the `node_modules` to the `exclude` folder list, or to use a explicit file array.