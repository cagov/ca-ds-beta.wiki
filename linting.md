We want to lint all packages in this repository to conform to the [open-wc eslint](https://open-wc.org/guides/tools/linting-and-formatting/) config. Every new component that includes javascript should have lint commands run against it. 

## Adding linting

To add linting to your module make the following modifications to the package.json:

Add these lines to the script section
```
    "lint:eslint": "eslint --ext .js . --ignore-path .gitignore",
    "lint:eslint:fix": "eslint --ext .js . --ignore-path .gitignore --fix"
```

Add this eslint config section after the scripts section:
```
  "eslintConfig": {
    "extends": [
      "@open-wc/eslint-config"
    ]
  },
```
ESLintConfig is a compilation of es-lint settings from several sources, as recommended by [open-wc eslint](https://open-wc.org/guides/tools/linting-and-formatting/).

Make sure you have these dependencies in the devDependencies section:
```
    "@open-wc/eslint-config": "^4.3.0",
    "eslint": "^7.32.0",
    "eslint-config-prettier": "^8.3.0",
    "eslint-plugin-lit": "^1.5.1",
```

Then run ```npm install``` to add new packages

Then you can run the lint reporting command in your module's directory:
```
npm run lint:eslint
```

That command will not change any code but will audit the files you have specified in the command list with the --ext argument, we can include multiple comma separated values here: --ext .js,.html

The lint command will report how many issues it could automatically fix if you run with the --fix argument.

Run the second command to automatically fix everything eslint can do safely. This will modify your code:
```
npm run lint:eslint:fix
```

## Fixing issues manually

Issues that cannot be safely fixed automatically are flagged and must be fixed manually. Here is an example of an error:

/components/accordion/src/index.js
```
  113:44  error  Unary operator '++' used                                                      no-plusplus
```

This eslint config does not allow use of the ++ operator. More information can be found by looking up the rule in the eslint config docs: <a href="https://eslint.org/docs/rules/no-plusplus">https://eslint.org/docs/rules/no-plusplus</a>

The docs will describe the reason for the rule and provide examples of valid and invalid uses.

In this case there is also an object option we could use if we wanted to allow this operator in a specific use case where it is still safe.

### Long lines in comments

We have a few instances where we have long lines in our JSDoc comments at the start of components. This information is consumed by the wca-analyzer command run as explained in the component readme to generate custom-elements.json file. The custom-elements.json file follows a standard format so it can be used to power component galleries or to include your component in a larger cross design system component comparison tool.

Splitting lines so that long comments span multiple lines does not cause problems with the custom-elements creation script, the line breaks get included with \n into the custom-element.json file.

If splitting long comments is not desired we can tell eslint to skip sections by wrapping them in:
```
/*eslint-disable */
```
and
```
/*eslint-enable */
```

## eslintignore

The example eslint scripts use .gitignore for the list of file patterns to ignore. We are generating and checking in a dist file for our components and we probably want to ignore that during linting because it produced duplicate errors. Modify the eslint command to reference a new .eslintignore file instead of .gitignore if a different set of patterns is needed, use the same gitignore format.

## After fixing lint issues in an existing component

You can test a component manually by running the following command at the root of the design-system repository:
```
npm run start
```
This launches a local web server and loads the file at /components/index.html

You can edit that file to add, remove or update links to individual component's preview.html pages. 

The top link on the components/index.html page goes to the base-css switcher page at http://localhost:8000/components/base-css/preview.html which will display all components and allow toggling between different site's css variable files..

^ These local browsing pages are primitive and will be replaced by better component gallery site when we have time

If you are checking in changes to a component you should bump the package version and publish the latest version to npm once code changes are approved. New package versions published to npm will result in dependabot notifications going out to all our repositories which have subscribed to updates. Dependabot will automatically open PRs to upgrade the packages with new versions available. It could be set to automatically merge these PRs when the update is a minor version signifying no breaking changes.

## Nested lint config conflicts

FYI if we setup linting at the repository root level with the same eslint config it will not run unless the similar eslint configs in contained directories package.json files are removed.


## conflicts with prettier

I ran into some issues where this eslint config and prettier started fighting about formatting. Running them in the order seen in the components/menu/package.json solved these issues. These tools are both great, prettier covers way more than just javascript so we are using it by default in our IDEs and would like to run it pre-commit on all components just like we are doing with the menu component.
