From [Step 04: Looping](https://gatling.io/docs/current/advanced_tutorial#step-04-looping)

```
  val applyPagination = repeat(5, "n") {
    exec(http("/computers?p=" + "${n}")
      .get("/computers?" + "p=" + "${n}")
      .check(status.is(200)))
    .pause(longPause)
  }
```