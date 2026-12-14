# AI-55 Test Log

Record actual results after running the app. Do not mark a test as passed unless you performed it.

| Test | Input / scenario | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|
| 1 | Valid CSV with 150+ rows | CSV accepted | Not tested | Not tested |
| 2 | Empty CSV | Clear empty-file error | Not tested | Not tested |
| 3 | CSV missing `review_text` | Missing-column error | Not tested | Not tested |
| 4 | CSV with fewer than 150 rows | Minimum-row warning/error | Not tested | Not tested |
| 5 | Stars value outside 1–5 | Invalid-stars error | Not tested | Not tested |
| 6 | Invalid date | Invalid-date error | Not tested | Not tested |
| 7 | Duplicate review IDs | Duplicate-ID error | Not tested | Not tested |
| 8 | Device value other than Android/iOS | Invalid-device error | Not tested | Not tested |
| 9 | Review requesting two features | Groq classification and useful backlog title | Not tested | Not tested |
| 10 | Review in another language | Classification result manually checked | Not tested | Not tested |

## Manual cluster inspection
Inspect at least three backlog clusters. Check whether the assigned reviews genuinely describe the same issue/request.

| Cluster title | Review IDs inspected | Correct grouping? | Notes |
|---|---|---|---|
| Cluster 1 | To be completed | Not tested | |
| Cluster 2 | To be completed | Not tested | |
| Cluster 3 | To be completed | Not tested | |

## One prompt improvement and re-test
- Original prompt issue observed:
- Exactly one prompt change made:
- Re-test inputs:
- Result before change:
- Result after change:
- Did it help? Explain honestly:

## Responsible-AI checks
- [ ] Used synthetic or non-confidential test data.
- [ ] Checked that usernames/emails are removed before API submission.
- [ ] Did not expose or commit the API key.
- [ ] Manually inspected three clusters.
- [ ] Recorded actual test outcomes.
