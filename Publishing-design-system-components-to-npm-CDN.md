### Authentication (one-time only)

1. Make sure you have [npm credentials and local machine authentication](https://github.com/cagov/design-system/wiki/How-to-publish-a-package-to-npm).
2. Make sure you have [AWS CLI credentials and local machine authentication](https://github.com/cagov/design-system/wiki/AWS-cli).

### MAJOR Change Pre-flight Check

1. Regression test component in other sites as needed
2. Document upgrade path
3. Include broadband and other sites we know are using the code
4. Draft communications (if necessary)

### All Change Pre-flight Check

1. Review `README`
2. Review name and version number in package.json
3. Review and fix all security vulnerabilities
4. Test all scripts
    1. `build`
    2. `html:preview`
    3. `test`
5. Update `CHANGELOG`

### Publish

Go to the package in question

```
cd design-system/components/[package]
npm publish --access public
```

Note that on `npm publish`, the `prePublishOnly`###  hook fires. [Details](https://github.com/cagov/design-system/blob/main/components/README.md#publish)

### Versioning

[semver.org](https://semver.org/) | MAJOR.MINOR.PATCH

**MAJOR**

* Change that breaks markup
* Change that moves assets
* Change in approach
* Major changes in components
* Consider:
  * Variable name changes

**MINOR**

* Non-breaking changes (style)
* minor changes in all components

**PATCH**

* Hotfixes - A change made to the game deemed critical enough that it cannot be held off until a regular release.

**References**

[design-system/README.md at main · cagov/design-system](https://github.com/cagov/design-system/blob/main/components/README.md)

