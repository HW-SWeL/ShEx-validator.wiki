##Current State

https://github.com/HeriotWattMEng2015/ShEx-validator/tree/typeFinder has the code

As per the README the usage now looks like this
```js
var ShEx = require('ShEx-validator');

var schemaText = "...";

var dataText = "...";

var startingNodes = {
    "STARTING NODE" : "NODE SHAPE",
    ...
};

var callbacks = {
    schemaParsed: function (schema) {...},
    schemaParseError: function (errorMessage) {...},
    dataParsed: function (data) {...},
    dataParseError: function (errorMessage) {...},
    validationResult: function (validationResult) {...},
    shapeFindingResult: function(shapes) {...}
};

var options = {
    closedShapes: true|false,
};

var validator = new ShEx.Validator(schemaText, dataText, callbacks, options);

validator.findShapes();

validator.validate(startingNodes);
```


a Validator object has these functions:
```js
v.updateSchema(schemaText);
v.updateData(dataText);
v.findShapes();
v.validate(startingNodes);
```

updateSchema and updateData do what you would expect and mean that both don't have to be parsed every time anything changes. callbacks and options can be safely modified directly ie. `validator.callbacks.validationResult = function(result) {...};`

`findShapes()` returns an object where the keys are the names of the nodes in the data file ie. `'<http://rdf.ebi.ac.uk/chembl/chembl>'` and the values are either null if it didn't find a matching shape or the shape name if it did ie. `'<SummaryLevelShape>'`.

`validate(startingNodes)` is the same function as before except startingNodes is now an object of exactly the form returned by findShapes. Obviously however the user might want to change which nodes get validated against which shapes. If the shape is null ie. `{ "<http://rdf.ebi.ac.uk/chembl/chembl15>": null}` is passed in then nothing will be validated.


##Future
The plan is for findShapes to not only return the exact matches (ie. those that already pass the validate function but to also return the shape with least errors so as to guess which shape it is closest to being valid to).

Also parseSchema will be updated to return a clear set of possible shapes and parseData will be updated to return a clear set of possible nodes.

This should allow the UI to have fairly good defaults (w/o hardcoding them) but also flexible in letting the user pick which nodes get validated against which shapes