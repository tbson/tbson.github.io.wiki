* **DO NOT** use arrow function for function run inside life-cycle functions. Do it if you want to f**k yourself when writing test cases.
* Mock normal function: `jest.spyOn(Component.prototype, 'functionName')`
* Mock arrow function: `jest.spyOn(instance, 'functionName')`
* Mock with implementation `jest.spyOn(instance, 'functionName').mockImplementation(() => {})`
* Test mock called: `expect(mockFunction).toHaveBeenCalled()`
* Test mock called with params: `expect(mockFunction.mock.calls[0][0]).toEqual('test')` mean: first parameter of first call of mockFunction is `test`
