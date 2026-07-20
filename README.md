# NexaFlow Logistics Demo

This repository is the GitHub source for the NexaFlow release-safety demo.

The approved fulfillment worker memory is initially:

```env
NEXAFLOW_FULFILLMENT_WORKER_MEMORY_MB=32
```

A merged pull request that lowers this value to 8 MB is ingested by Company
Brain. Company Brain combines the GitHub change with the NexaFlow Slack
incident and Alibaba OSS runbook, then suspends release promotion for human
review.

No deployment or external action is executed automatically.

## Demo change

Create a branch and change the value in `deploy/fulfillment.env` from `32` to
`8`, open a pull request, and merge it. The signed GitHub webhook will deliver
the merged change to Company Brain.

