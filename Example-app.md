This code is taken directly from the tutorial.

## `./lib/app.js`
```js
import express from 'express';
import bodyParser from 'body-parser';
import http from 'http';
import Autonym, {AutonymResponder} from 'autonym';
import handleError from './handle-error';

process.on('unhandledRejection', handleError);

const app = express();
app.use(bodyParser.json({}));

app.use(new Autonym(__dirname).middleware);
app.use(new AutonymResponder(handleError).middleware);

http.createServer(app).listen(process.env.PORT, err => {
	if (err) { return handleError(err); }
	console.log(`Listening on port ${process.env.PORT}`);
});
```

## `./lib/handle-error.js`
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

## `./lib/models/person.model.js`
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

## `./lib/policies/is-self.policy.js`
```js
import {ForbiddenError} from 'autonym-client-errors';

function isSelf (req) {
	if (req.query.userId !== req.resourceId) {
		throw new ForbiddenError('You do not have permission to update this resource');
	}
}

export default isSelf;
```

## `./lib/schemas/person.schema.json`
```json
{
	"id": "Person",
	"type": "object",
	"policies": {
		"findOneAndUpdate": "isSelf"
	},
	"properties": {
		"firstName": {"type": "string", "minLength": 1, "maxLength": 20},
		"lastName": {"type": "string", "minLength": 1, "maxLength": 20},
		"clientId": {"type": "string", "minLength": 1, "maxLength": 10}
	},
	"required": ["firstName", "lastName", "clientId"]
}
```

## `./package.json`
```json
{
  "name": "test-api",
  "version": "0.1.0",
  "scripts": {
    "start": "PORT=3000 POSTGRES_CONNECTION=\"postgres://YOURUSERNAME@localhost:5432/YOURDBNAME\" nodemon ./lib/app.js --exec babel-node"
  },
  "devDependencies": {
    "babel-cli": "^6.10.1",
    "babel-preset-node5": "^11.1.0",
    "babel-preset-stage-2": "^6.5.0",
    "nodemon": "^1.9.2"
  },
  "dependencies": {
    "autonym": "^0.4.0",
    "autonym-client-errors": "^0.2.1",
    "autonym-postgres-store": "^0.4.1",
    "body-parser": "^1.15.2",
    "express": "^4.14.0",
    "instance-of-name": "^0.1.0"
  }
}
```

## `./.babelrc`
```json
{
	"presets": ["node5", "stage-2"]
}
```