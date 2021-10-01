We want to lint all packages in this repository to conform to the open-wc eslint config. Every new component that includes javascript should have lint commands run against it. 

To add linting to your module make the following modifiations to the package.json:

Add these lines to the script section
```
    "lint:eslint": "eslint --ext .js . --ignore-path .gitignore",
    "lint:eslint:fix": "eslint --ext .js . --ignore-path .gitignore --fix"
```

Add this eslint config section under the scripts section:
```
  "eslintConfig": {
    "extends": [
      "@open-wc/eslint-config"
    ]
  },
```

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

FYI if we setup linting at the repository root level with the same eslint config it will not run unless the similar eslint configs in contained directories package.json files are removed.