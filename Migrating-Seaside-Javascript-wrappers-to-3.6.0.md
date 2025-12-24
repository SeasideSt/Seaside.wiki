Seaside 3.6.0 changed the implementation of the Javascript code generation to use a canvas with brushes instead of writing characters onto a stream. While the existing API of the `JSObject` hierarchy for Javascript generation remains unchanged, developers of Javascript wrappers or any Seaside user who implements `javascriptContentOn:` or `javascriptOn:` methods needs to migrate their implementation of these methods from a `Stream` type argument to a `JSCanvas` type argument.

### Why was this changed?
Prior to 3.6.0, Javascript generation was performed on an intermediate String instance which was then written onto the response document. The creation of an intermediate String is now avoided which improves memory use and the response speed. In particular when generating JQuery DOM manipulation scripts, the generated Javascript code often includes large strings with embedded html. In addition, the implementation of the Javascript string encoding was located on the JSStream class instead of being part of the WAEncoder hierarchy.

### Migration Guide
Review and change all your custom implementations of `javascriptOn:` and `javascriptContentOn:` to use `JsCanvas` type argument.
 