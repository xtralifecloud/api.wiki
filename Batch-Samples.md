# Hello World

## simple batch, returning a string

### code

```

function __helloworld(params, customData, mod) {
	"use strict;"
	// don't edit above this line // must be on line 3
	return { "message" : params.request.text + " world!" }
}

```

### invoke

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


