# Estimating free-tier capacity

## Keep the units straight

Model each quota separately. Use the provider's actual units, including GB versus GiB. If two providers meter the same transfer independently, count it against each allowance. Avoid counting it twice on the same meter.

- **Cost per successful action** = attributable consumption, including failures, cancellations and retries, divided by successes. If nothing succeeded, report the wasted resources. Never multiply by retries a second time.
- **Daily demand per active user** = sum of each action's frequency times its unit consumption. Weight mutually exclusive user groups by share. Model peak periods separately.
- **Available budget** = max(0, free allowance − usage so far − future fixed and shared demand − reserve). If starting from the displayed balance, skip the deduction for usage so far. Explain the reserve.
- **Steady daily active users** = available budget divided by remaining days and by daily demand per user, rounded down. Use a fresh full-period budget to estimate sustainable capacity. Daily limits reset independently. For partial days and growth, model each interval separately.
- Unknown denominators need a range or a measurement. A verified zero means that resource does not constrain the action. Model monthly unique users from new and returning cohorts. Multiplying daily users by days yields user-days, not unique people.
- Take the minimum only across comparable capacity estimates. Check rate limits, concurrency, timeouts and hard limits separately. For example, 30 actions per second with four downstream calls each generate 120 calls per second before bursts or retries.
- Project persistent storage from current usage and net daily growth. Include indexes, backups, retained versions, temporary copies and deletion delays. Check 30, 90 and 365 days where relevant. Avoid a depletion date when growth is uncertain or nonpositive.

## Worked example: a photo journal

All numbers are fictional and already exclude fixed demand and reserves. Assume a 30-day month, five browsing sessions per active user per day and four compute calls per session. Each session initially transfers 1 MB.

| Resource | Available | Daily use per user | Daily users before | Daily users after |
| --- | ---: | ---: | ---: | ---: |
| Compute | 24,000 calls/day | 20 calls | 1,200 | 1,200 |
| Image bandwidth | 90,000 MB/month | 5 MB → 2 MB | 600 | 1,500 |

Loading thumbnails on demand cuts each session to 0.4 MB with unchanged call counts. Bandwidth falls 60%. Overall capacity rises from 600 to 1,200 daily users. Further image compression alone cannot raise that ceiling.

With 10 full days left and only 16,000 MB available, the new design supports 800 daily users this month. A target of 1,000 would need another 4,000 MB this month, even though a full month would suffice. At eight sessions a day, full-month capacity drops to min(750, 937) = 750 daily users.

Validate time to first useful image, scrolling, access to originals, repeat visits and failure recovery. Include any extra storage or compute for generating thumbnails before recommending the change.
