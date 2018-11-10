* **DO NOT** use arrow function for function run inside life-cycle functions. Do it if you want to f**k yourself when writing test cases (or try to use `instance.forceUpdate()` right after mock implemented).
* **DO NOT** render list of elements without a wrapper -> Enzyme can not debug such component.
* Mock normal function: `jest.spyOn(Component.prototype, 'functionName')`
* Mock arrow function: `jest.spyOn(instance, 'functionName')`
* Mock with implementation `jest.spyOn(instance, 'functionName').mockImplementation(() => {})`
* Test mock called: `expect(mockFunction).toHaveBeenCalled()`
* Test mock called with params: `expect(mockFunction.mock.calls[0][0]).toEqual('test')` mean: first parameter of first call of mockFunction is `test`

Why we wouldn't use arrow function inside life-cycle function, especially inside `componentDidMount`?

Because arrow function inside component equal instance function, it's fine when using it inside React component but it will be source of troubles when we writing test cases.

Testing is about timing, when we `render/shallow` a component, `componentDidMount` will be fired before we create mock for that function. So, that function actual called inside `componentDidMount` before our mock realize it -> mock would say it never call.