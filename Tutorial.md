This tutorial will take you through building an Autonym API application from scratch. In these examples, we'll touch on each feature of Autonym by building an API for managing Person objects that are stored in a Postgres database. Needless to say, you'll want to have a recent version of Node/NPM installed as well as Postgres.

In addition, all examples of Autonym use features of ES6 that will require running with [Babel](http://babeljs.io/). This tutorial does include what is needed to get a Babel application running, but we don't cover ES6 features here. We recommend checking out [the ES6 features list by lukehoban](http://git.io/es6features) as a guide for any unfamiliar syntax.

Click Example app in the navigation to see the end result.

## Installation
Let's start with a totally blank application. Create a new directory, change into it, and `npm init` and follow the wizard to create a new `package.json` in your project.

Next, we'll install some dependencies to transpile the Babel source into ES5 at runtime. We'll also install [nodemon](http://nodemon.io/), which is just a convenient tool that watches your source code for changes and automatically restarts the API server.

```bash
npm install --save-dev babel-cli babel-preset-node5 babel-preset-stage-2 nodemon
```

To run this app, you can use the `nodemon` executable instead of just `node`. However, we want to override the command that nodemon executes when the watched files change -- instead of running the `node` executable, it needs to run `babel-node`.

Let's open up `package.json`. Under the `scripts` section, we can add a `start` script that will serve as an aliased shortcut to our command.

```json
"scripts": {
  "start": "nodemon ./lib/app.js --exec babel-node"
}
```

The last thing we need to do is create a file called `.babelrc` in our project directory and populate it with:

```json
{
	"presets": ["node5", "stage-2"]
}
```

This is enough to get a Babel app running; now let's install our normal dependencies.

```bash
npm install --save express body-parser autonym autonym-postgres-store autonym-client-errors instance-of-name
```

Since Autonym is just middleware, you'll of course need to stand up or have an existing Express application, hence the express and body-parser dependencies. We'll cover why we need the last two later in this guide.

## Code
### `./lib/app.js`
This file serves as the entry point into the application and stands up an Express server.

```js
import express from 'express';
import bodyParser from 'body-parser';
import http from 'http';

const app = express();
app.use(bodyParser.json({}));

app.get('/', (req, res) => res.json({message: 'Hello world!'}));

http.createServer(app).listen(3000, err => {
	if (err) { throw err; }
	console.log('Listening on port 3000');
});
```

This is a bare-bones Express application. If you run this app with `npm start`, if everything goes well, you'll see a `Listening on port 3000` in your stdout. Visiting `http://localhost:3000/` in your browser or favorite REST client (we're fans of [Postman](https://www.getpostman.com/)) should yield the JSON `{"message":"Hello world!"}`.

### `./lib/app.js` (2)
Let's make a few improvements before we continue: we'll replace the literal `3000` with an environment variable so it can be controlled by the service running our app. We'll replace `throw err;` with a reusable `handleError` function for our application. And we'll register a listener for the `unhandledRejection` event, which will fire if any promises throw exceptions that aren't caught elsewhere in the application (just in case -- Node swallows up unhandled promise rejections, unlike synchronous exceptions, which will crash the application).

```js
import express from 'express';
import bodyParser from 'body-parser';
import http from 'http';
import handleError from './handle-error';

process.on('unhandledRejection', handleError);

const app = express();
app.use(bodyParser.json({}));

app.get('/', (req, res) => res.json({message: 'Hello world!'}));

http.createServer(app).listen(process.env.PORT, err => {
	if (err) { return handleError(err); }
	console.log(`Listening on port ${process.env.PORT}`);
});
```

We'll want to make an adjustment now to set the `PORT` environment variable. You can `export` it, add it to your bash profile, or simply modify your `start` script in `package.json` like so:

```json
"scripts": {
  "start": "PORT=3000 nodemon ./lib/app.js --exec babel-node"
}
```

Of course, we also imported a `./handle-error` file, so let's define the `handleError` function next.

### `./lib/handle-error.js`
This will just be a small file exporting a reusable function. This function will be called when errors occur and can choose to log them out, send alerts to your on-call team, or crash the application.

For now, we're just going to throw the error, which will crash the app.

```js
function handleError (err) {
	setImmediate(() => { throw err; });
}

export default handleError;
```

Note that we wrapped it in a `setImmediate` call. This is because Express' default error when an exception is thrown during a request is to catch it and pass it to a generic "error middleware", which simply logs the exception and carries on. If an error makes it this far, we'd like to crash the app to reset its state. If we wrap the code in a `setImmediate` call, it can't be caught by Express, since it will be thrown after Express finishes with the request.

Alright, let's actually start integrating Autonym into our Express application.

### `./lib/app.js` (3)
To add Autonym, we need to import it. Then, because Autonym is just Express middleware, we can simply add an `app.use()` call with a new instance of Autonym.

```js
import express from 'express';
import bodyParser from 'body-parser';
import http from 'http';
import Autonym, {AutonymResponder} from 'autonym';
import handleError from './handle-error';

process.on('unhandledRejection', handleError);

const app = express();
app.use(bodyParser.json({}));

app.get('/', (req, res) => res.json({message: 'Hello world!'}));

app.use(new Autonym(__dirname).middleware);
app.use(new AutonymResponder(handleError).middleware);

http.createServer(app).listen(process.env.PORT, err => {
	if (err) { return handleError(err); }
	console.log(`Listening on port ${process.env.PORT}`);
});
```

A couple of things are going on here:
* We created a new instance of the `Autonym` class, passing `__dirname` into the constructor. `__dirname` is a sort of constant that refers to the absolute path to the currently executing file (i.e. the path to `./lib`). Autonym will attempt to import various "components" from this given directory by searching for files that match a pattern.
* We mounted the `autonym.middleware` middleware onto the app. Now, all requests will pass through the instance of Autonym at this stage in the middleware stack. Of course, since we mounted it after our `app.get()` middleware (which does not call `next`), our hello world example will not pass through Autonym. The best way to adapt existing applications with Autonym is to add the Autonym middleware near the bottom of the stack, so as to not affect existing APIs.
* We also mounted `new AutonymResponder(handleError).middleware`. The `autonym.middleware` will validate and process the request, but the `autonymResponder.middleware` middleware will actually send it to the client. These are deliberately kept separate so that you can tweak the response however you like in between these two handlers. Note that the `AutonymResponder` constructor takes a `handleError` function. In addition to passing the error to the client, this function can be used to capture and handle errors.

Now that we have Autonym mounted, we should get an error when trying to run our application. This is because Autonym is looking for files in that `__dirname` directory and not finding any. Let's set up the proper structure. Inside our `./lib` directory, create three subdirectories: `models`, `schemas`, and `policies`.

Now we can go through each of these components.

### `./lib/models/person.model.js`
This will be a very simple model that will represent a person. Models are just classes that extend from the `Model` abstract class that is exported by Autonym.

```js
import {Model} from 'autonym';

class Person extends Model {
}

export default Person;
```

This model doesn't do much yet! But, if we create some static methods with specific names, we can start to add functionality to our model. Let's start with the `_find()` method, which should return a list people.

### `./lib/models/person.model.js` (2)
```js
import {Model} from 'autonym';

class Person extends Model {
	static _find (query) {
		return Promise.resolve([]);
	}
}

export default Person;
```

By defining this function, we've now added the ability for our API to "get people." The abstract Model class noticed that the `_find()` function was defined, so it will call it any time you make an API request to `/people`. Your function *must* return a promise and that promise *must* pass back an array. We're just using an empty array for now.

There are four other CRUD methods (`_create()`, `_findOne()`, `_findOneAndUpdate()`, `_findOneAndDelete()`) which are described in more detail in the API reference. Note that if any of them aren't set on your model, it's okay -- your user will just receive a method not allowed error. However, note that `_findOne()` *must* be set up in order for `_findOneAndUpdate()` and `_findOneAndDelete()` to work.

Go ahead! Hit `http://localhost:3000/people` and you should get back `[]`.

We can define a number of additional static methods, which are enumerated in the API documentation. However, making these for all our models is tedious, which is why we have the `autonym-postgres-store` plugin. Let's give it a whirl.

First, let's create a Postgres database and add a new table to hold people.

```sql
CREATE TABLE people (
	id BIGSERIAL PRIMARY KEY,
	first_name VARCHAR(255) NOT NULL,
	last_name VARCHAR(255) NOT NULL,
	employer_id BIGINT NOT NULL
);
```

Note that the primary key has to be a column called `id` for Autonym to work.

We also need to tell Autonym how to connect to our Postgres store. This is done with another environment variable, so you can pop open your bash profile or your `package.json` and add `POSTGRES_CONNECTION=\"postgres://YOURUSERNAME@localhost:5432/YOURDBNAME\"` to it.

### `./lib/models/person.model.js` (3)

Next, we can leverage the Postgres store extension in our model.

```js
import {Model} from 'autonym';
import PostgresStoreFactory from 'autonym-postgres-store';

const PostgresStore = PostgresStoreFactory();

class Person extends Model {
	static _init () {
		this.store = new PostgresStore('people');
		super._implementDefaultStoreCrudMethods(this.store);
	}
}

export default Person;
```

Here, we've attached a static `_init()` method. It creates a new property on the class called `store` and instantiates a `PostgresStore`, passing in the name of our table. Then, we call `_implementDefaultStoreCrudMethods()`, which is a function on the abstract Model class, providing our store instance. All this fancy function does is copy the `create()`, `find()`, `findOne()`, `findOneAndUpdate()`, `findOneAndDelete()`, `serialize()`, and `unserialize()` functions from the store to our model class. This is basically just a quicker way of doing something like:

```js
static _create () { return this.store.create(...arguments); }
static _find () { return this.store.find(...arguments); }
static _findOne () { return this.store.findOne(...arguments); }
// ...
```

At this point, we've essentially defined our Person model, and it's fully integrated with Postgres. Using a REST client, try some requests:

* POST http://localhost:3000/people
  * Request: `{"firstName":"John","lastName":"Galt","employerId":"42"}`
  * Response: `{"id":1,"firstName":"John","lastName":"Galt","employerId":"42"}`
* POST http://localhost:3000/people
  * Request: `{"firstName":"Dagny","lastName":"Taggart","employerId":"42"}`
  * Response: `{"id":2,"firstName":"Dagny","lastName":"Taggart","employerId":"42"}`
* GET http://localhost:3000/people
  * Response: `[{"id":1,"firstName":"John","lastName":"Galt","employerId":"42"},{"id":2,"firstName":"Dagny","lastName":"Taggart","employerId":"42"}]`
* GET http://localhost:3000/people/1
  * Response: `{"id":1,"firstName":"John","lastName":"Galt","employerId":"42"}`
* PATCH http://localhost:3000/people/2
  * Request: `{"lastName":"Galt"}`
  * Response: `{"id":2,"firstName":"Dagny","lastName":"Galt","employerId":"42"}`
* GET http://localhost:3000/people?search[firstName][~]=dag
  * Response: `[{"id":2,"firstName":"Dagny","lastName":"Galt","employerId":"42"}]`
* GET http://localhost:3000/people?sort=+firstName
  * Response: `[{"id":2,"firstName":"Dagny","lastName":"Galt","employerId":"42"},{"id":1,"firstName":"John","lastName":"Galt","employerId":"42"}]`
* DELETE http://localhost:3000/people/1
  * Response: *no content*

### `./lib/schemas/person.schema.json`
So there we have a working model! However, you should probably see in your stdout a warning about missing a schema. Without JSON schema validation, this is a huge security violation. Any data can be sent to our API and the Postgres store will try to insert it, even if the columns don't exist, are of the wrong type, or worse -- are columns users shouldn't be allowed to write to (like `id`)!

Let's create a JSON schema for our Person model. Properties that aren't defined in the schema will be automatically discarded from the request, and the defined properties will be properly validated.

```json
{
	"id": "Person",
	"type": "object",
	"properties": {
		"firstName": {"type": "string", "minLength": 1, "maxLength": 20},
		"lastName": {"type": "string", "minLength": 1, "maxLength": 20},
		"employerId": {"type": "string", "minLength": 1, "maxLength": 10}
	},
	"required": ["firstName", "lastName", "clientId"]
}
```

Now, JSON schema validation will be properly enforced against any operations to the model.

### `./lib/handle-error.js` (2)
If you try sending an invalid request, you'll notice your app crashes. That's because the `handleError` method is crashing it when *any* error occurs. Let's make some adjustments.

```js
import instanceOf from 'instance-of-name';

function handleError (err) {
	if ('internalQuery' in err) {
		console.error(err);
	} else if (instanceOf(err, 'ClientError')) {
		console.log(err.message);
	} else {
		setImmediate(() => { throw err; });
	}
}

export default handleError;
```

Here we'll walk through some changes we made:
* We're "duck-typing" the error to see if it has an `internalQuery` property. If that property exists, it probably means the error originated from the Postgres database driver. This could mean something bad, but generally an erroneous query doesn't mean the app has to crash, it might be due to a misconfigured model or a search query that just wouldn't work. Let's log it out to stderr, but we'll keep the app going.
* The next condition checks if the error was derived from a class called `ClientError`. `ClientError` is a special class that Autonym uses for any errors that are the result of a bad request on behalf of the client. The app is totally fine, but the user got back an error message. Here, we're printing it out just for verbosity, but we could safely ignore these errors.
* Otherwise we'll continue with our default behavior and crash the app.

The last feature we'll explore in this guide is policies. Policies are a lot like Express middleware and are simply functions that perform sanitization and validation on requests that are beyond the capabilities of JSON schemas. Common functions of policies are:
* add a timestamp to every resource
* add hard-coded filters to searches to restrict result sets
* validate that the user has permission to perform the action

### `./policies/is-self.policy.js`
We're going to only allow people to make updates if they are editing themselves. Let's create a policy that checks some property on the request to see if it matches the resource being updated.

```js
import {ForbiddenError} from 'autonym-client-errors';

function isSelf (req) {
	if (req.query.userId !== req.resourceId) {
		throw new ForbiddenError('You do not have permission to update this resource');
	}
}

export default isSelf;
```

In this contrived example, our way of telling if the current user is the user being updated, we're simply checking a `userId` parameter in the query string. Horribly insecure, but easy to test. Note that we are throwing an instance of `ForbiddenError`. It is important that your policy throw some subclass of `ClientError`, such as `ForbiddenError`. Otherwise, the client will receive a generic 500 error and your app's `handleError` function will decide to crash it! Only throw other kinds of errors if an internal error occurred.

It doesn't matter what the function *returns*, unless it is a promise. If it's a promise, then the promise can resolve with anything, or reject and it will be treated just like the throw example.

You may also have noticed the `req.resourceId` property, which is nonstandard on the `req` object in Express. Autonym aggregates the `req` object with many properties, which are documented in the API reference.

Let's attach this policy to the `findOneAndUpdate` action, which we can do by modifying our schema.

### `./schemas/person.schema.json` (2)
```json
{
	"id": "Person",
	"type": "object",
	"policies": {
		"findOneAndUpdate": "isAdmin"
	},
	"properties": {
		"firstName": {"type": "string", "minLength": 1, "maxLength": 20},
		"lastName": {"type": "string", "minLength": 1, "maxLength": 20},
		"employeeId": {"type": "string", "minLength": 1, "maxLength": 10}
	},
	"required": ["firstName", "lastName", "clientId"]
}
```

Now if we reattempt a PATCH request on one of our people resources, we should get back a forbidden error. However, if we add `?userId=USERID` to the URL, we should get a successful response.

The `policies` object on the schema can have `*`, `create`, `find`, `findOne`, `findOneAndUpdate`, and `findOneAndDelete` definitions. The `*` applies to *all* CRUD operations and is always evaluated first.

The values in the `policies` object are actually "asynchronous boolean expressions." At their simplest, they're just names of policies. However, you can actually mix and match policies by using the syntax defined in [async-boolean-expression-evaluator](https://github.com/mmiller42/async-boolean-expression-evaluator). This allows you to combine policies, like `{"or": ["isAdmin", "isSelf"]}` or `{"and": ["isLoggedIn", {"or": ["isAdmin", "canChangePassword"]}]}`.

Hopefully this tutorial helped you get started with your first Autonym app! There's a lot more to it, and also a lot more work for us to do. Please let us know what you think in the Issues section, and as always, pull requests are welcome! Remember, there are more features and details available in the other sections of this wiki.