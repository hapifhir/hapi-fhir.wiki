# Coding Conventions

HAPI FHIR uses the `java.annotation.Nullable` and `javax.annotation.Nonnull` annotations (where relevant and useful), as opposed to the equivalent `org.jetbrains` annotations. See [this StackOverflow](https://stackoverflow.com/questions/43372109/notnull-nonnull-etc-all-dont-work-in-intellij-idea?rq=1) for a description on how to set this in IntelliJ.

# Code Style

The HAPI FHIR codebase uses the following code style conventions. We are not strict about these, but consistency is a good thing so please consider using them.

Variable naming:

* Parameters are named `theFoo`
* Fields are named `myFoo`
* Statics are named `ourFoo`
* Constants are named `FOO_CONSTANT`

The project also uses an [`.editorconfig`](https://editorconfig.org/) file to avoid ever worrying about tabs vs. spaces issues. There are plugins for most IDEs (and IntelliJ has built in support) for this format, so it is highly recommended to use it.

Test naming:

* Test classes end with `Test` (e.g. SubscriptionCanonicalizerTest) or `IT` (e.g. Batch2CoordinatorIT)
* Test classes named `*Test` should be safe to run in parallel.
* Any test that depends on external resources (e.g. Docker containers) or is otherwise unsafe to run in parallel should be named `*IT`.  These will be run as integration tests, one at a time, in isolated jvms.
* We are experimenting with a naming scheme for microtests (quick, narrow, unit-tests): test methods are named by template `methodName_StateUnderTest_ExpectedBehavior`.  See the first convention in this [list](https://dzone.com/articles/7-popular-unit-test-naming).
