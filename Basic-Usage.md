## Installation
- Clone the repo and go into it.
```bash
git clone https://github.com/Soulghost/Dyamk
cd Dyamk
```

- Run `install.sh`, it needs root to mkdir in /opt, you can check if it is safe by your self.
```bash
sh install.sh
```

- Some scripts are written in Python3, so you needs Python3 environment, if you don't have it, try [pyenv](https://github.com/pyenv/pyenv). 

## Configuration
- open the `DyamkInjector.xcodeproj` with Xcode in the `DyamkInjector` dir.
- change the build target to `Build Me`.
- open the `Build Settings` tab, and select the target `BuildMe`, find the configuration key `DYAMK_PYTHON3_PATH` and change it to your python3 path, you can use `which python3` in the shell to find it.

## How to get start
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