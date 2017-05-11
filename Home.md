# Class creation after typing only works on neko (not on js)

Hello Community,

why does the class creation via _Context.onAfterTyping()_ does not work on JavaScript?

It works on neko. So I assume, the error is not on my side.

I have simplified the algorithm to analyse the process.


## What the algorithm does

A class named 'NewClass' is given. It has a field that needs to be changed during compilation time after typing.

As the class itself can't be changed after typing, it is excluded within the callback _Context.onAfterTyping()_.

Within the same callback a surrogate class 'NewClassSurrogate' is created and the field 'x' is changed to "Great!". As the surrogate class has to be called replacing the 'NewClass' the original 'NewClass' needs to be redirected to the surrogate via @:native("package01.package02.NewClassSurrogate").

Thank you, Juraj, for this sophisticated approach. 

Is it a bug?


