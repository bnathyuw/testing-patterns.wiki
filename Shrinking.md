# What is it?

A technique used in [[Property-Based Testing]] to find the simplest possible case in which an unexpected behaviour occurs.

For example, if the tool finds that the string "1678465s9821983" cannot be parsed as an integer, it might progressively shrink this string until if finds that "s" cannot be so parsed.