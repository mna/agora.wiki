This article explains the internals of the agora virtual machine. All agora code is interpreted at runtime by a stack-based virtual machine that loops through the instructions until an unrecovered error (a panic in the runtime) is raised or until a return statement is executed.

All executable code is contained within a function, even the top-level module statements, which are implicitly part of the top-level function. This explains why the virtual machine is located in the /runtime/funcvm.go file.

When the execution context starts running an agora program (via `runtime.Module.Run(...)`), what happens is that the top-level function of this module (the one at index 0 in the list of function prototypes) is called. Calling an agora function results in the following steps:

* A function VM is instantiated for the function prototype. This is similar to the relationship between a class and an instance of the class - the many instances of the same function prototype may be created and run, and each one maintains its own separate state, like the *program counter*, *stack* and *stack pointer*.
* The `this` keyword is set for the instance of the function. It is `nil` unless the function is called on an object (i.e. with the syntax `obj.FunctionField(args)`).
* The function is pushed onto the frames stack of the execution context.
* The function is executed.
* On return, the function is popped from the frames stack of the execution context.

The rest of this article will focus on "the function is executed" part.

