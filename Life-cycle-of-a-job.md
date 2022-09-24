### Job Creation
1. A Job requester submits a Job, attaches the dataset and payment for the Job Fee.
2. The Job launcher receives and processes the job.  It will first determine the best chain to launch the job to and then create an on-chain escrow contract that contains the job details and the job fee (HMT).  The Job now goes into a “Pending” state and a Job creation event is emitted.

### Job Distribution
3. An Exchange Oracle detects this event and checks to see if the job is in a pending state, if it is it will claim the job.
4. The exchange oracle will then split the job up into its constituent tasks (a job can contain up to 100 tasks) and distribute the tasks to individual users.
5. The Users (workers) will perform their tasks and return their responses back to the exchange oracle.
6. The exchange oracle will then submit these answer to the Recoding Oracle for validation.

### Job Validation
7. The Rec Oracle, will compare each task and determine which tasks meet the threshold for acceptable work.  This threshold is set during the Job creation process and can be found in the manifest file which is attached to the escrow contract.
8. The recording oracle will forward successfully completed tasks to the Reputation oracle

### Job Compensation
9. The Reputation Oracle will update worker reputations and pay out individual workers

