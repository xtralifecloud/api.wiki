*write a user transaction*

We want to implement a "welcome bonus" when the user reach a place.

### server side code

```
function __welcomebonus(params, customData, mod) {
	"use strict;"
	// don't edit above this line // must be on line 3
	var self = this;
	var user_id = params.user_id;
	var domain = this.game.getPrivateDomain();
    return self.tx.transaction(domain, user_id, {"bonus" : 10 }, "welcome bonus").spread (function (newbalance, triggered) {
      mod.debug(JSON.stringify(newbalance));
    	return { "totalbonus" : newbalance.bonus };
    });
}
```

### client invocation 

```
CHJSON config;
config.Put("name", "welcomebonus");
CHJSON params;
CUserManager::Instance()->Batch(MakeResultHandler(this, &Handle), &config, &params);
```

### results

```
{
"totalbonus" :  100,
...
}

```
