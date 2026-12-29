## V. Cost
 
Estimate made with AWS Pricing Calculator on 29/12/2026.
Region: Asia Pacific (Singapore). On-Demand pricing, no Reserved Instances or Savings Plans.
Free tier is NOT subtracted (gross price), except where the calculator applies it automatically.
 
Estimate link: https://calculator.aws/#/estimate?id=e8323b3f4ac93638c1104daef9c6d70a0ceb31d1
 
### Assumptions
 
- 1 month = 730 hours. Peak time = 4 hours per day. Outside peak, 1 server is always running (buffer).
- Each EC2 t3.small runs 3 game server processes (3 matches). Servers needed = ceil((matches + 2) / 3).
- Each slot sends a heartbeat every 10 seconds. Clients poll GET /match every 1.5 seconds, average wait 10 seconds.
- Warm pool keeps stopped servers. Stopped servers only pay for EBS (8 GB gp3 each).
- WebGL download is 15.8 MB per first visit. One match sends about 0.33 MB over wss.
- Lambda: 256 MB, arm64, 42 ms average duration (measured in CloudWatch Logs Insights).
 
| Scenario | Peak servers | ASG max | Players / month | Matches / month |
|---|---|---|---|---|
| Demo | 2 | 4 | 20 | 10 |
| Small (low traffic) | 5 | 20 | 1,000 | 47,450 |
| Busy (popular) | 15 | 20 | 3,000 | 156,950 |
 
### Monthly cost (USD)
 
| Service | Demo | Small | Busy |
|---|---|---|---|
| EC2 t3.small | 22.48 | 32.12 | 64.25 |
| EBS gp3 | 3.07 | 15.36 | 15.36 |
| Public IPv4 | 4.26 | 6.08 | 12.17 |
| API Gateway (HTTP API) | 1.15 | 2.78 | 7.01 |
| Lambda (arm64) | 0.32 | 0.77 | 1.92 |
| DynamoDB (on-demand) | 1.02 | 2.40 | 5.94 |
| CloudFront | 0.04 | 5.84 | 18.11 |
| S3 | 0.01 | 0.01 | 0.01 |
| CloudWatch | 1.76 | 2.12 | 3.05 |
| Cognito, EventBridge Scheduler, SSM | 0.00 | 0.00 | 0.00 |
| **Total per month** | **34.11** | **67.48** | **127.82** |
| **Total per year** | **409.32** | **809.76** | **1,533.84** |
 
The calculator applies some free tiers automatically: Cognito (10,000 MAU), EventBridge Scheduler (14 million invocations) and CloudWatch dashboards (3). Without them, the totals would be 37.45, 85.52 and 175.86 USD per month.
 
EC2 and public IPv4 are about 78% of the demo cost. Serverless parts (API Gateway, Lambda, DynamoDB) stay under 15 USD per month even in the busy scenario.
 
### Cost per match
 
| | Small | Busy |
|---|---|---|
| 3 matches per server (current) | 0.0014 USD | 0.0008 USD |
| 1 match per server | about 0.0021 USD | about 0.0016 USD |
 
Running 3 matches on one server cuts the cost per match by about one third (small) to one half (busy).
 
### Cost optimization
 
- **Auto Scaling:** extra servers run only at peak time. Demo: 851.7 server hours instead of 1,460 for 2 fixed servers (about 19 USD/month saved). Busy: about 76 USD instead of about 344 USD for 15 fixed servers.
- **3 matches per EC2:** saves about 34 USD/month (small) and 128 USD/month (busy) compared with 1 match per server.
- **Buffer of 2 slots (1 spare server):** players get a match at once. A buffer of 2 spare servers would cost about 23 USD/month more.
- **Warm pool:** A stopped server only costs about 0.77 USD/month for EBS, but it is ready in 17-22 seconds instead of about 2 minutes.
- **No NAT Gateway:** game servers use public subnets, and builds are downloaded through a free S3 Gateway Endpoint. This saves about 43 USD/month.
- **No Load Balancer:** a CloudFront Function routes each wss connection to the right server and port. This saves about 18-20 USD/month.
- **Serverless control plane:** API Gateway HTTP API, Lambda on arm64 and DynamoDB on-demand are paid per request, so the cost is close to 0 when nobody plays.
- **Scale in with a 5 minute delay** and **turn off the scheduler when not in use:** no idle servers outside demos.
- **AWS Budgets** and tags (Project, Owner) to watch the cost.
 
### Clean-up
 
Disable the EventBridge schedule first, remove scale-in protection, set the Auto Scaling group desired capacity to 0, delete the warm pool, then delete the other resources.
