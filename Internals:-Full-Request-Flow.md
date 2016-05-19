Before Execution:

1. Request sent to EventService, the service will queue it on the requested Executor. 

   * During this time, request can be cancelled.

2. Executor executes this the Request. 
   * During this time, request can no longer be cancelled.

During Execution: 

1. If there are any dependencies, execute the dependencies in order.
      * if any of them emits a fatal failure, call OnCompletion and terminate with null result. 
2. If there are any requirements, check the requirements with the results from dependencies. 
      * if any of the requirements are not satisfied, call OnCompletion and terminate with null result.
3. Process the current action. (Generates processed result).
      * deliver the result. 
      * if result is a fatal failure, call OnCompletion and terminate with this result. 
4. If there are any chained requests, execute them in order. 
      * if any of them emits a fatal failure, call OnCompletion and terminate with processed result. 
5. Result will be delivered by the requesting process.