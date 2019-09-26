## On request

Callback will called when server ready to handle request.
State is empty object. It will be injected to procedure and allow like `this.state`.

```javascript
import JayRPC from 'jayrpc';


class MyMiddleware extends JayRPC.Middleware {
    async onRequest(request, state) { // do something }
}
```

## On Response

It will be called when procedures returnes all results and server ready to wright response.

```javascript
import JayRPC from 'jayrpc';


class MyMiddleware extends JayRPC.Middleware {
    async onRespone(response, state) { // do something }
}
```

## Before call

It callback will called before call procedure. If request has many batches then before request called every time.

```javascript
import JayRPC from 'jayrpc';


class MyMiddleware extends JayRPC.Middleware {
    async beforeCall(procedure, request) { // do something }
}
```

## After call

It callback will called after call procedure. Call rules like before call callback.

```javascript
import JayRPC from 'jayrpc';


class MyMiddleware extends JayRPC.Middleware {
    async afterCall(procedure, response) { // do something }
}
```