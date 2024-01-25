Welcome to the SmallObjects wiki!

C·lang has made good progress recently, and time came for prototyping an Interpreter
which runs "in" the native machine stack, no extras (by SISD CPUs) address- or index
registers for "[spilling](https://discourse.llvm.org/t/did-clang-ever-address-the-issue-of-spilling-cfi-related-values-onto-the-stack/70059)".

Within [C·lang](https://releases.llvm.org/17.0.1/tools/clang/docs/ReleaseNotes.html)´s capabilities, a new OO calling-convention was designed for parting-up: message sends (+primitive dispatch) and -returns, separated into subfunctions, by callee and call site: a receiver is pushed (tos), then maybe (arity) arguments, before invocation; then upon return the callee cleans (arity) arguments and the CPU holds the result ([oop, tagged pointer](https://en.wikipedia.org/wiki/Tagged_pointer#Advantages)); with the tos unchanged until now, bytecodes either pop the [tos](https://en.wikipedia.org/wiki/Stack_machine#Stack_storage:~:text=top%20of%20stack) (statement.) or assign the result (value) to the tos position, otherwise the current statement is just doing [cascade](https://en.wikipedia.org/wiki/Method_cascading#Smalltalk) and the tos (receiver) is the same for another message.

The Interpreter maintains stack-frames in the same way as C·lang does it, here based on [stdcall](https://link.springer.com/chapter/10.1007/978-3-030-68285-9_22#:~:text=stdcall). And 1× few (define) macros were needed for teaching C·lang how messages are sent (+primitives dispatched), and how methods execute.

+It was clear from the outset, that ContextPart/-s ([receiver & message & activated method](https://www.jot.fm/issues/issue_2008_03/article4/index.html#:~:text=message%20receiver)) have to expand their explorative scope, and for that, 1× [_Thread_local](https://link.springer.com/chapter/10.1007/978-3-540-31985-6_10#:~:text=allocate%20thread%2Dlocal%20storage) oop holds `tlsMemory` (sole instance of ObjectMemory).