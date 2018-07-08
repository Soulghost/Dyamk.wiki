All of your code should go in the `DyamkCodePlayground` class in the `DyamkInjector` Project, there is a `__dyamk_debug_code_goes_here` function for you, you can think it as the main function for your dylib.

```objc
void __dyamk_debug_code_goes_here() {
    // your code
}
```

## Start with a new ViewController
Because the dylib will be inject and run again and again, so we needs to clear up the context everytime, so we would better create a new controller and dismiss the last one each time, there is a method in `DyamkUIAspectTool` for you to create and find controllers.

You can create a new controller by call `dya_presentControllerForDebug` function like this, and as you can see, we named the controller "self" to simulator we are work in the controller itself.
```objc
void __dyamk_debug_code_goes_here() {
    UIViewController *self = dya_presentControllerForDebug();
}
```