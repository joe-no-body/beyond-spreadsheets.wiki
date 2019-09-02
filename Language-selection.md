Criteria:

- Easy for beginners to understand
- Good DSL support
- Functional
- ~Able to run both on the server and in the browser~
    - Rejected: server-side only for user code
- Preferably not too far from typical spreadsheet formula syntax

Points to decide:

- [ ] Should the application language be the same as the project implementation language?

Some initial considerations:

- ~Scheme - fits all but spreadsheet formula syntax~
    - Rejected: syntax too disjoint and unfamiliar
- Python - not very functional, not great at DSLs, but it's really well known and documented
- JavaScript - starting with a web POC makes JS tempting as an easy way out but undesirable in every other way
- Kotlin - has a lot of functional constructs, very strongly typed, DSL support, KotlinJS is a thing (but immature)
- Elixir - highly functional, great concurrency and streaming primitives, built-in macro(/DSL) support, but new and occasionally weird
