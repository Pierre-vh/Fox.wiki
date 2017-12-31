The error reporting is quite simple. It works using a singleton, where you call methods such as `reportError`,`logInfo`,etc..
When in debug mode, it shows the file & line where the error happened, this is quite useful for debugging, because sometimes you can have 2 error that are exactly the same, but come from different sources.

A Set of macro exist to easily report errors in a non verbose way, see ` Moonshot/src/Moonshot/Common/Errors/Errors.h`



4 Levels Exist:

* **[LOG]** -> Logging. Nothing special, just the program telling you what it's currently doing.

* **[WARNING]**-> "Errors" that do not perturbate the execution. Watch out for them, try to fix them if possible, but you'll likely be fine, even if you don't.

* **[ERROR]** -> Errors that perturbate the program, and caused it to stop the interpreting process early.

* **[CRITICAL]** -> Okay. Scary stuff. Theses should never happen in normal use. If you found something that caused a critical error, tell me ! (With a code sample that reproduces the problem)

When you call reportXXX method, the "state" is updated to one of the following : `WARNING ERROR CRITICAL` and the state can be reset to `GOOD` with `resetStatus`. This is never really used outside of tester classes. (And you _shouldn't_ reset the error state yourself ! 😄 )

**For now, the whole interpreter doesn't generate particularly meaningful error message. They point the location of the error correctly, but don't provide enough information to solve it easily yourself, and the current solution will not scale well with large files. Reworking that whole part is planned later, because I'm currently focusing on making a complete implementation of the language first**