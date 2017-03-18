# Add a Redis command

Adding a command is a simple task.  
Choose a command from the list of [redis commands](https://redis.io/commands) which isn't yet implemented (list in [the README](https://github.com/fugazi-io/connector.node.redis/blob/master/README.md)) and implement it in the same way the existing commands are implemented.

The application is uses the [node_redis](https://github.com/NodeRedis/node_redis) package to access the running redis service.

All commands reside in the same file: [scripts/src/redis.ts](https://github.com/fugazi-io/connector.node.redis/blob/master/scripts/src/redis.ts), and they all have the same format:

```
function COMMAND_NAME(ctx: connector.CommandHandlerContext) {
	// execute command on redis
}
command(
	"COMMAND_NAME",
	DESCRIPTOR,
	HANDLER
);
```

## Examples

### DBSIZE (GET no params)
```
function dbsize(ctx: connector.CommandHandlerContext) {
	if (!client) {
		errorResponse(ctx, "not connected", 400);
	}

	return new Promise((resolve, reject) => {
		if (!client!.dbsize((err: Error, size: number) => {
				successResponse(ctx, size);
				resolve(size);
			})) {
			const msg = "failed to get dbsize";
			errorResponse(ctx, msg);
			reject(msg);
		}
	});
}
command(
	"dbsize",
	{
		title: "DBSIZE command",
		returns: "number[numbers.integer]",
		syntax: [
			"dbsize",
			"DBSIZE"
		],
		handler: {
			endpoint: "dbsize"
		}
	},
	{
		path: "/dbsize",
		method: "get",
		handler: dbsize
	}
);
```

### GET (GET with path params)
```
function get(ctx: connector.CommandHandlerContext) {
	if (!client) {
		errorResponse(ctx, "not connected", 400);
	}

	const key = ctx.params.key;

	return new Promise((resolve , reject) => {
		if (!client!.get(key, (err: Error, value: string) => {
				if (err) {
					errorResponse(ctx, err.message);
					reject(err);
				} else {
					try {
						value = JSON.parse(value);
					} catch (e) {}

					if (value == null) {
						errorResponse(ctx, "key not found");
					} else {
						successResponse(ctx, value);
					}
					resolve(value);
				}
			})) {
			const msg = `failed to get ${ key }`;
			errorResponse(ctx, msg);
			reject(msg);
		}
	});
}
command(
	"get",
	{
		title: "GET command",
		returns: "any",
		syntax: [
			"get (key string)",
			"GET (key string)"
		],
		handler: {
			endpoint: "get/{key}",
			method: "get"
		}
	},
	{
		path: "/get/:key",
		method: "get",
		handler: get
	}
);
```

### SET (POST)
```
function set(ctx: connector.CommandHandlerContext) {
	if (!client) {
		errorResponse(ctx, "not connected", 400);
	}

	const { key, value } = ctx.request.body;

	return new Promise((resolve, reject) => {
		if (!client!.set(key, normalize(value), (err: Error, obj: string) => {
			successResponse(ctx, `successfully set "${ key }" to ${ JSON.stringify(value) }`);
			resolve(`successfully set "${ key }" to ${ value }`);
		})) {
			const msg = `failed to set ${ key }`;
			errorResponse(ctx, msg);
			reject(msg);
		}
	});
}
command(
	"set",
	{
		title: "SET command",
		returns: "ui.message",
		syntax: [
			"set (key string) to (value any)",
			"SET (key string) to (value any)"
		],
		handler: {
			endpoint: "set",
			method: "post"
		}
	},
	{
		path: "/set",
		method: "post",
		handler: set
	}
);
```

### DEL (DELETE)
```
function del(ctx: connector.CommandHandlerContext) {
	if (!client) {
		errorResponse(ctx, "not connected", 400);
	}

	let keys: string[];

	if (ctx.request.body.key) {
		keys = [ctx.request.body.key];
	} else if (ctx.request.body.keys) {
		keys = ctx.request.body.keys.split(",");
	} else {
		errorResponse(ctx, "expecting 'key' or 'keys' in body", 400);
		return;
	}

	return new Promise((resolve, reject) => {
		if (!client!.del(keys, (err: Error, value: number) => {
				if (err) {
					errorResponse(ctx, err.message);
					reject(err);
				} else {
					const msg = `removed ${ value } keys`;
					successResponse(ctx, msg);
					resolve(msg);
				}
			})) {
			const msg = "failed to remove keys";
			errorResponse(ctx, msg);
			reject(msg);
		}
	});
}
command(
	"del",
	{
		title: "DEL command",
		returns: "ui.message",
		syntax: [
			"del (key string)",
			"DEL (key string)",
			"del (keys list<string>)",
			"DEL (keys list<string>)",
		],
		handler: {
			endpoint: "delete",
			method: "delete"
		}
	},
	{
		path: "/delete",
		method: "delete",
		handler: del
	}
);
```