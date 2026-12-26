i wondered if it is possible to implement the c compiler in a true single pass. however it requires more than i expected.

the first problem is labels. they end in a :
this requires peeking. is this truly one-pass? we could treat it as a different token kind, which is kind of a "smart tokenizer".

the next big problem is variadic args.
if we treat comma-separated expressions, the pointer ends up at the end of the args. this would break top-read variables.
so we could leave a base pointer at the back. we push the thing being called. store the offset of the stack. then, push the parameters (which are just comma separated expressions that are already pushed anyway)
then we call from the base pointer.
this means accessing parameters from the bottom, and locals from the top. annoying, but it works.
currently i'm doing a more complex compiler but maybe i will revisit this later.
