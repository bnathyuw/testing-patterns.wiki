# What is it?

A way to introduce [[Test Double]]s.

Some systems make it very difficult to inject dependencies, but allow dependency assemblies to be hot-swapped, which provides a back door for introducing test doubles. Some Database servers provide examples of this pattern.

In this technique, the real dependency assembly is replaced with one that provides [[Stub]]s, [[Mock]]s, or other test doubles with compatible interfaces to those of the real assembly.