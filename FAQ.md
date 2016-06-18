# HELP! Unrecognised node type
This warnings comes from [CodeNameService](https://github.com/angular/dgeni-packages/blob/master/jsdoc/services/code-name.js) and means that there's no meaningful name found for the given code point. To support more matches check [built-in matchers](https://github.com/angular/dgeni-packages/tree/master/jsdoc/services/code-name-matchers), create another one and register it with `codeNameService`

```js
package.config(function(codeNameService, getInjectables) {
  codeNameService.matchers = codeNameService.matchers.concat(getInjectables(require('./custom-code-name-matchers')));
});
```

If you'll find new matcher useful for the `dgeni-packages` feel free to submit a PR there.