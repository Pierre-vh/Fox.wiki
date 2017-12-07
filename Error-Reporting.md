The error reporting is quite simple.

4 Levels Exist:

* **[LOG]** -> Logging. Nothing special, just the program telling you what it's currently doing.

* **[WARNING]**-> "Errors" that do not perturbate the execution. Watch out for them, try to fix them if possible, but you'll likely be fine, even if you don't.

* **[ERROR]** -> Errors that perturbate the program, and caused it to stop the interpreting process early.

* **[CRITICAL]** -> Okay. Scary stuff. Theses should never happen in normal use. If you found something that caused a critical error, tell me ! (With a code sample that reproduces the problem)