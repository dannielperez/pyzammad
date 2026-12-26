# Ticket state names

Live UniqueOS acceptance linked TEST ONLY case 3a940f04-adc3-4716-a491-6c57c7f23048 to Zammad ticket 98053 and replayed the same mapping. The projected state was `4`. A read-only expanded request against that same ticket returned `closed` and priority `2 normal`.

Request `expand=true` for ticket reads and exact-number searches so the existing parser receives readable names. Preserve IDs and all timeout, authentication, exact-match and ambiguity checks. No extra request or write retry is introduced. Mutation responses retain their current contract; subsequent reads supply expanded labels.

Regression: two tests failed before the fix (`4` versus `closed`). Full suite after fix: 25 passed. Ruff check and formatting passed. No deployment or merge performed. UniqueOS must adopt the reviewed SDK commit, deploy, and refresh the case projection before this display gap is closed on the live application.
