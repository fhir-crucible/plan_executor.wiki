The `plan_executor` library is the part of Crucible that executes tests against HL7 FHIR servers.

Crucible has two varieties of tests: `suites` and `TestScript`

### Suites
Suites are the built-in tests authored in the Ruby programming language. These tests predate the existence of `TestScript` and are located in [`lib/tests/suites`](https://github.com/fhir-crucible/plan_executor/tree/master/lib/tests/suites).

### TestScript
The [TestScript](http://build.fhir.org/testscript.html) is a FHIR resource that defines standard test procedures that a "TestScript Execution Engine" can programmatically execute against a FHIR Server.

The `plan_executor` is an open-source reference implementation of a TestScript Execution Engine.

The default TestScripts are located in [`lib/tests/testscripts/scripts`](https://github.com/fhir-crucible/plan_executor/tree/master/lib/tests/testscripts/scripts).


