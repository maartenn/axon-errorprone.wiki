Whenever a subscription query result is used and the `updates()` method is called then the `initialResult()` method has to be called first. This has to be done to make sure you won't miss any updates, even if you don't expect any results at first. The initialResult will make sure the updates will be buffered before it's called.

Take a look at the example from Axon Samples: 


```
 public <U> Mono<U> sendAndReturnUpdate(Object command, SubscriptionQueryResult<?, U> result) {
        /* The trick here is to subscribe to initial results first, even it does not return any result
         Subscribing to initialResult creates a buffer for updates, even that we didn't subscribe for updates yet
         they will wait for us in buffer, after this we can safely send command, and then subscribe to updates */
        return Mono.when(result.initialResult())
                .then(Mono.fromCompletionStage(() -> commandGateway.send(command)))
                .thenMany(result.updates())
                .timeout(Duration.ofSeconds(5))
                .next()
                .doFinally(unused -> result.cancel());
        /* dont forget to close subscription query on the end and add a timeout */
    }
```

For more info see; 
[Github axon samples](https://github.com/AxonIQ/code-samples/tree/master/subscription-query-rest) or use the direct link to the [method](https://github.com/AxonIQ/code-samples/blob/390c4f691a20b4a6d8a98574cce611c3e571f368/subscription-query-rest/src/main/java/io/axoniq/dev/samples/CommandController.java#L50)  