# Lockstep Recall: Hackathon Build Log (End of Day 1)

## Completed on Day 1
1. **Core Infrastructure (AWS CDK)**
   - Bootstrapped and deployed `LockstepIamStack`, `LockstepDemoStack`, and `LockstepControlStack`.
   - Resolved CDK circular dependencies by separating inline policies out of `IamStack`.
   - Fixed X-Ray sampling rule constraint errors blocking CloudFormation synthesis.

2. **Security and Data Plane**
   - Defined least-privilege IAM roles (`AgentRole`, `ControlPlaneRole`, `ExecRole`).
   - Scoped `ExecRole` so it can only be assumed by the Control Plane during active incidents with a bound `ExternalId` (`inc_*`).
   - Provisioned the append-only audit ledger using DynamoDB (`TransactWriteItems`) and S3 Object Lock (WORM).

3. **Validation and Testing**
   - Verified 225 offline pytest assertions covering `causal`, `control`, `memory`, `agents`, `schemas`, and `brakebench` modules.
   - Verified MAD z-score anomaly filtering isolates the root-cause microservice from noisy traces.

4. **Repository Setup**
   - Removed a recursive 96 GB `cdk.out` cache directory.
   - Rewrote local commit history into 5 feature commits and pushed to `main` (`https://github.com/lRunel/AWSolotl.git`).

## In Progress (End of Day 1)
- `LockstepDemoStack` CloudFormation rollout was in `CREATE_IN_PROGRESS` while updating the temporary `nginx` container port from `8080` to `80` for ALB health checks.

## Follow-up Items (Day 2)
1. Run `npx cdk deploy --all` to sync the port 80 health-check update.
2. Swap temporary `nginx:latest` containers in `demo_stack.py` for `services/demo-app/web/Dockerfile` and `services/demo-app/payments/Dockerfile`.
3. Trigger `/chaos` on the ALB to simulate an outage, feed the ADOT/X-Ray DAG to the Bedrock agent, and route the proposed `ActionPlan` through Gates 1-5 and `ExecRole`.
