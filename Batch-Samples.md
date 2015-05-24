# Hello World

## simple batch, returning a string

### server side code

```

function __helloworld(params, customData, mod) {
	"use strict;"
	// don't edit above this line // must be on line 3
	return { "message" : params.request.text + " world!" }
}

```

### client invocation 

```
	CHJSON config;
	config.Put("name", "helloworld");
	CHJSON params;
	params.Put("text", "hello");
	CUserManager::Instance()->Batch(MakeResultHandler(this, &Handle), &config, &params);

```

### results

```
	{
		"message" :  "hello world!";
		...
	}

```


