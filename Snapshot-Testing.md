**Snapshot Testing Definition:** Snapshot tests are taking a snapshot of your code at a certain point in time and then comparing it to a reference snapshot file stored alongside the test. The test will fail if the two snapshots do not match. If the change is unexpected, you have a problem, if expected then the reference snapshot needs to be updated to the new version of the component.

**Best Practices**

These are the best practices to follow when using snapshots as a testing tool.


**Treat snapshots as code**

* Commit snapshots and review them as part of your regular code review process. 
* Ensure that your snapshots are readable by keeping them focused and short.

**Tests should be deterministic**

* Running the same tests multiple times on a component that has not changed should produce the same results every time. 
* Snapshots should not include platform specific or other non-deterministic data.

**Use descriptive snapshot names**

* Use descriptive tests and snapshot names for snapshots. The best names describe the expected snapshot content.