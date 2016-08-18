# Configure web-app
## Override Templates
### Create folder with new templates
Folder should be open for read and contain one or more templates in the `website` subfolder. Folder structure should be the same as in [website](https://github.com/wingedfox/dgeni-alive/tree/70c64dbe28bc8ccb1609e4602b86b3df67222d83/src/packages/website/templates/) package.
### Add templates
Template files should be placed under `website/views` subfolder within template folder in order to be detected and used by dgeni.

E.g. if you'd like to change the footer, you have to add `website/views/footer.html` to the template root. Absolute path should look like `/opt/www/docs/custom-templates/website/views/footer.html`.

#### Template definitions
- **[content.html](../src/package/website/templates/app/views/content.html)** - content pane
- **[footer.html](../src/package/website/templates/app/views/footer.html)** - footer
- **[main.html](../src/package/website/templates/app/views/main.html)** - root template
- **[navbar.html](../src/package/website/templates/app/views/navbar.html)** - top navbar
- **[sidebar.html](../src/package/website/templates/app/views/sidebar.html)** - left sidebar

### Register new template folder with grunt
Add config option
```js
templatePaths: [
  'path_to_templates_relative_to_Gruntfile'
]
```
to your Gruntfile.
### Register new template folder with docgen
Take docgen package and directly update list of the locations in templateFinder component.
```js
docgen.Package()
  .config(function(templateFinder) {
    templateFinder.templateFolders.unshift('absolute_path_to_templates');
  });
})
```

## Override a whole website
Website has been refactored and `dgeni-alive` now contains 3 independent packages
- [website](../src/package/website) - contains web-app scripts, styles and templates and depends on the following packages
- [search](../src/package/search) - search index builder
- [navigation](../src/package/navigation) - navigation info provider

In order to replace default web-app with desired one you have to override the list of the packages, default one is
- jsdoc-ext - extensions to dgeni-packages/jsdoc
- ngdoc-ext - extensions to dgeni-packages/ngdoc
- links-ext - extensions to dgeni-packages/links
- website - website package, building docs web-app

### Override packages with grunt
Add packages option to override default ones
```js
packages: [
  'dgeni-alive/jsdoc-ext',
  'dgeni-packages/examples',
  'my-custom-web-app'
]
```
to the Gruntfile.
### Override packages with docgen
```js
docgen.Package([
  'dgeni-alive/jsdoc-ext',
  'dgeni-packages/examples',
  'my-custom-web-app'
]);
```