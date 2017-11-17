# What is it?

A smell that occurs when several tests describe the same behaviour.

This can often be spotted when a single code change causes several tests to fail.

The solution is to identify the tests that are not contributing anything, and delete them.