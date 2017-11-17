# What is it?

Exercising a subclass of the class under test, rather than the class itself. Behaviour that uses external code can be extracted to methods that are then overridden in the test class.

# When is it used?

This technique is particularly helpful when you start to [[Characterise|Characterisation]] legacy code. It allows [[Seam]]s to introduced into a class under test without altering the constructor or properties of that class.

As the code becomes better characterised, it becomes safer to refactor it, and this technique should usually be dropped in favour of other techniques for introducing [[Test Double]]s.