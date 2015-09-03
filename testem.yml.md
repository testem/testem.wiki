Segments accepted in `testem.yml`
===

framework
---
test framework to load into context and absorb output from
 - `jasmin` : default, comes with `expect`
 - mocha (does not come with anything. to include expect, should, or anything. you have to add it yourself :( )
 - qunit (I didn't play with it)

src_files:
---
source files to load into context.
it should specify ALL sources, including System-Under-Test, and Test-Harness.

example:
```
src_files:
  - node_modules/should/should.js
  - ./lib/**.js
  - ./test/*.js
```

preprocessors
---
TBD

launch_in_dev
---

```
launch_in_dev:
 - Chrome
 - Opera
 - Safari
```

launch_in_ci
---

```
launch_in_ci:
 - All
```

