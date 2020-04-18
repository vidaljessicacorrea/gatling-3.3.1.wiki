As you know Gatling provides two ways to create scripts: using the [recorder](https://gatling.io/docs/current/quickstart#using-the-recorder) or creating your own objects. 

Using the recorder is easy and fast, but this did not help you on the future to maintain your script. Your script is going to be on one class and with hardcode values. 

I recommend to improve the script using your own objects. 

For example. I created and object called Computers to have all the functions related to it, 

```
object Computer {

  val goHomePage = exec(http("/")
      .get("/")
      .check(status.is(200)))
    .pause(shortPause)

}
```

Once you have your chains created you can create an scenario object where you can customize the actions to be performed during the execution

```
object ScenarioTest {

  val searchComputers = scenario(ScenarioName.SEARCH_COMPUTERS)
    .exec(Computer.goHomePage)
    .exec(Computer.searchComputersByKeyword)

  val navigateComputers = scenario(ScenarioName.NAVIGATE_COMPUTERS)
  .exec(Computer.goHomePage)
  .exec(Computer.searchComputersByKeyword)
  .exec(Computer.getComputersByID)
  .exec(Computer.goHomePage)
  .exec(Computer.applyPagination)
  .exec(Computer.openNewComputer)
  .exec(Computer.saveComputerByID)
}
```

If you use this approach is going to be easy to maintain and read. 

At last, you can create different simulation using your scenarios:

```
package simulations

import baseConfig.BaseSimulation
import scenario.ScenarioTest
import io.gatling.core.Predef._
import scala.language.postfixOps

class TestSearchSimulation1 extends BaseSimulation {


  setUp(
    ScenarioTest.navigateComputers.inject(atOnceUsers(totalUsers))
  ).protocols(httpConf)

}
```

