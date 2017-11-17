# What is it?

A service that runs in the same process as a test, providing equivalent behaviour to a service which would usually be in a different process.

# Examples

* An in-memory web server can allow the testing of code within a web framework without deploying it to a real server.
* An in-memory database can test the behaviour of the code.
* An in-memory SMTP server can test email sending without needing to set up and access mailboxes.
