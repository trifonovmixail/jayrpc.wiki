## Set procedure name

```javascript
import JayRPC from 'jayrpc';


class MyProcudeure extends JayRPC.Procedure {
    static get name() {
        return 'proc.name'
    }
}
```

## Validate params by json schema

Params will be chacked before procedure call.

```javascript
import JayRPC from 'jayrpc';


class MyProcudeure extends JayRPC.Procedure {
    static get name() {
        return 'proc.name';
    }

    static get paramsSchema() {
        return {
            type: 'object',
            properties: {
                num: {
                    type: 'integer',
                },
            },
        };
    }
}
```

## Call procedure

```javascript
import JayRPC from 'jayrpc';


class MyProcudeure extends JayRPC.Procedure {
    asyc call() {
        return null;
    }
}
```


## Clean params

Yu can clean params object if it need.

```javascript
import JayRPC from 'jayrpc';


class MyProcudeure extends JayRPC.Procedure {
    asyc call() {
        // this.params is {id: 1, created: 2, updated: 3, ...};
        this.cleanParams(['id', 'created', 'updated']);
        // this.params is {...}
    }
}
```
