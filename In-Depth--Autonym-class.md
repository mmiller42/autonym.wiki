The Autonym class creates a new middleware instance that can be mounted to your Express application.

## Constructor arguments

The first argument to the constructor is typically the absolute path to the location of your `models`, `schemas`, and `policies` directories. For instance, if the file where you instantiate Autonym is located at `/home/jgalt/app/app.js` and your Autonym components live in `/home/jgalt/app/auto/models`, `/home/jgalt/app/auto/schemas`, and `/home/jgalt/app/auto/policies`, then you would pass in `__dirname + '/auto'`.

Note that all three directories must exist for Autonym to load the app, even if they are empty for the time being. If you have no policies, for example, you might want to add a `.gitkeep` file in your directory, which will make sure the directory gets committed to Git even if it's empty.

Inside these directories, Autonym will load files if their names match these patterns:
* **Models:** `^models/(.+)\.model\.js$` (i.e. anything in the `models` directory named `ANYTHING.model.js`
* **Schemas:** `^schemas/(.+)\.schema\.json$` (i.e. anything in the `schemas` directory named `ANYTHING.schema.json`
* **Policies:** `^policies/(.+)\.policy\.js$` (i.e. anything in the `policies` directory named `ANYTHING.policy.js`

Sometimes, the directory-based setup may not work for your application. For example, maybe you need to fetch your schemas from another API and pass them in instead of pulling them directly off the filesystem. In this case, you can instantiate Autonym by passing the three kinds of components directly into the constructor, like the following example.

```js
new Autonym({
	models: {
		Person: class Person extends Model {...}
	},
	schemas: {
		Person: {"id": "Person", "type": "object", ...}
	},
	policies: {
		isLoggedIn: function isLoggedIn (req) {...}
	}
});
```

Note that in this case, unlike the directory structure, if you have no components of the given type you do not need to pass it in, e.g. if you have no policies, the `policies` object is optional.

## How components are named

It is important to understand the rules behind how components are named and referenced in the Autonym application.

### Models
Models are referenced by the name of the class that the model file exports. So for instance, if you write:

```js
class Person extends Model {
}

export default Person;
```

Then the model will be referenced by the name *Person*. This is important to note, as if two model files export a class with the same name, **the latter will overwrite the former**. The Autonym convention is to always export a named class to reduce ambiguity, but take care to name your classes uniquely!

You can also export an anonymous class, e.g.:

```js
export default class extends Model {
};
```

In this case, the model will be named according to how Autonym is constructed:
* If you instantiate Autonym using a path to your components directory, then Autonym will take the part of the filename before `.model.js`, and convert it to PascalCase. For example, a file named `green-apple.model.js` that exports an anonymous class will result in a model named `GreenApple`.
* If you instantiate Autonym using an object with component references, the key on the models object will be used. For example, `{models: {GreenApple: require('../apple')}}` (where `../apple.js` exports an anonymous class) will result in a model named `GreenApple`.

### Schemas
Schemas are referenced by the `id` property on the schema. So, for instance, if you write:

```json
{
	"id": "Person",
	"type": "object",
	...
}
```

Then the schema will be referenced by the name `Person`. *To match a schema with a model, the `id` of the schema MUST match the `name` of the model.*

Like models, it is important that no two schemas are assigned the same `id`, as the latter will overwrite the former. The Autonym convention is to always export a named schema to reduce ambiguity, but take care to name your schemas uniquely!

You can also omit the `id` property from the schema. In this case, they will be named by the same rules that apply to models, i.e. if loaded by directory, the filename will be converted to PascalCase, and if loaded by passing in an object, the key on the object will be used.
* If you instantiate Autonym using a path to your components directory, then Autonym will take the part of the filename before `.schema.json`, and convert it to PascalCase. For example, a file named `green-apple.schema.json` that exports a schema without an id will result in a schema named `GreenApple`.
* If you instantiate Autonym using an object with component references, the key on the schemas object will be used. For example, `{schemas: {GreenApple: require('../apple.json')}}` (where `../apple.json` exports a schema without an id) will result in a schema named `GreenApple`.

### Policies
Policies are referenced by the name of the function that the policy file exports. So for instance, if you write:

```js
function isLoggedIn (req) {
	...
}

export default isLoggedIn;
```

Then the policy will be referenced by the name `isLoggedIn`. Like models and schemas, ensure that every policy is named uniquely, as latter policies will overwrite former policies if they are named the same. The Autonym convention is to always export a named function to reduce ambiguity, but take care to name your policies uniquely!

You can also export an anonymous function, e.g.:

```js
export default function (req) {
	...
};
```

In this case, the policy will be named using similar rules to the models, but using camelCase instead of PascalCase.
* If you instantiate Autonym using a path to your components directory, then Autonym will take the part of the filename before `.policy.js`, and convert it to camelCase. For example, a file named `is-logged-in.policy.js` that exports an anonymous function will result in a policy named `isLoggedIn`.
* If you instantiate Autonym using an object with component references, the key on the policies object will be used. For example, `{policies: {isLoggedIn: require('../loggedin')}}` (where `../loggedin.js` exports an anonymous function) will result in a policy named `isLoggedIn`.