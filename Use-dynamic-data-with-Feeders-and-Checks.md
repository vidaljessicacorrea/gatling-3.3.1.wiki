I followed the steps from [Step 03: Use dynamic data with Feeders and Checks](https://gatling.io/docs/current/advanced_tutorial#step-03-use-dynamic-data-with-feeders-and-checks)

For example:

```
  val searchComputersByKeyword = feed(FeedersFiles.keywords)
    .exec(http("/computers?f=" + "${KEYWORD_NAME}")
    .get("/computers?f=" + "${KEYWORD_NAME}")
    .check(status.is(200)))
    .pause(shortPause)
```