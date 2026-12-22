# Size a workflow

Any shop that installs the plugin can turn it on, so size it for a large shop, not for the fixture.

1. **Count** the records of a large shop, the elements of each loop, and the actions per run and per day.
2. **Compare** with each limit, and correct the estimate from a run in a test shop.

   | Limit | Value |
   | --- | --- |
   | One node output | 6 MB |
   | Outputs a run holds at once; a finished loop element keeps only its last node's | 50 MB |
   | Active time of a run | 30 minutes |
   | Pages of one list | [pages.md](pages.md) |
   | Subbly's rate limit | 300 private API requests a minute per shop, and one at a time on cancel, item delete, and the invoice actions |
   | Another provider's rate limit | its docs |
   | Shop's daily email limit | [emails.md](emails.md) |

3. **Stop early**: when there is nothing to do, end the run before it reads a large list.
4. **Rework** what does not fit: drop elements that need nothing, return only fields a later node reads, or split the list across runs.

Done when every limit has a third to spare.
