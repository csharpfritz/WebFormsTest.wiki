There is a TON to test in Web Forms and the direction that this project is evolving needs to be clear so that developers know what and when the features they want to test will be available.

*  v0.3
  -  Rehydrate controls on a page
  -  New pre-compilation process to load and compile page objects before test suites are started
*  v0.4
  -  "Run to event" processing - specify and event in the page lifecycle and let the page be constructed and run to that event
*  v0.5
  -  No modifications necessary: During pre-compilation process specify that pages that should be testable and the harness should modify and inject code necessary to make those pages inherit from TestablePage.