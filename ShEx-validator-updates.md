##New features

https://github.com/HeriotWattMEng2015/ShEx-validator/tree/typeFinder has the code

As per the README the usage now looks like this
```js
var ShEx = require('ShEx-validator');

var schemaText = "...";

var dataText = "...";

var startingShapes = {
    "SHAPE" : "SHAPE DEFINITION",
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

validator.validate(startingShapes);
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

##Callback changes

To avoid the UI side having to interact with RDF.js as much as possible the parsedSchema and parsedData callbacks now receive these params.
```js
schemaParsed = {
    shapeDefinitions: ["SHAPE NAME", ...]
}

dataParsed = {
    shapes: ["SHAPE"],
    triples: [RDF.Triple]
}
```

The only object which is coming direct from RDF.js is the RDF.Triple and this is because any future changes to are unlikely to change the format of this object much.

##Future
The plan is for findShapes to not only return the exact matches (ie. those that already pass the validate function but to also return the shape with least errors so as to guess which shape it is closest to being valid to).

This should allow the UI to have fairly good defaults (w/o hardcoding them) but also flexible in letting the user pick which nodes get validated against which shapes