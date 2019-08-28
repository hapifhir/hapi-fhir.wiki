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