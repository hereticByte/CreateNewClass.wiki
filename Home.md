# Class creation after typing only works on neko (not on JS)

Hello Community,

why does the class creation via _Context.onAfterTyping()_ does not work on _JavaScript_?

It works on neko. So I assume, the error is not on my side.

I have simplified the algorithm to analyse the process.


## What the algorithm does

A class named _'NewClass'_ is given. It has a field that needs to be changed during compilation time after typing.

As the class itself can't be changed after typing, it is excluded within the callback _Context.onAfterTyping()_.

Within the same callback a surrogate class _'NewClassSurrogate'_ is created and the field _'x'_ is changed to _"Great!"_. As the surrogate class has to be called replacing the _'NewClass'_ the original _'NewClass'_ needs to be redirected to the surrogate via _@:native("package01.package02.NewClassSurrogate")_.

Thank you, Juraj, for this sophisticated approach. 

But as I said, it only works on neko. Not on JS.
Is it a bug?


