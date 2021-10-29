PGPainless uses [slf4j](http://www.slf4j.org/) as an abstraction layer for various logging frameworks.
That means that PGPainless will integrate into your application seamlessly and make use of your logging framework of choice.

Furthermore PGPainless makes use of [logback](http://logback.qos.ch/) as its preferred logging framework.
Logback is used in JUnit tests and is an optional runtime dependency.
Should you not want to use logback, you can simply choose not to explicitly depend on it.
In that case slf4j will fall back to a no-operation logger implementation, given that no other slf4j-compatible logging framework is set up on your end.