This is an overview of the `gh-actions-stats` platform infrastructure.
## [Firebase](#)

# v0.2.X
## [AWS](#)
We are using AWS and Serverless to provide our backend infrastructure.
API Gateway, Lambdas and SQS are used to receive analytic data pulses, process that data and persist is on our database.
- [CollectActionStats](https://github.com/michmich112/gh-action-stats/wiki/CollectActionStats)
- [[GetBadge]]
- [[RefreshBadge]]

## [Supabase](#)
We use Supabase for our backend persistence (Postgresql) and front-end API.