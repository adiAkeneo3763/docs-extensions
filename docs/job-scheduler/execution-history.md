# Execution History

Every time a scheduled job runs, it is recorded here. Use this page to check that your jobs are running and to spot failures quickly.

Go to **Job Scheduler → Execution History**.

![Execution History](./assets/history/execution-history.webp)

| Column | Meaning |
|---|---|
| **Job Name** | The scheduled job that ran |
| **State** | **Pending**, **Queued**, **Running**, **Retrying**, **Completed**, **Failed**, **Cancelled**, or **Timed Out** |
| **Trigger** | How the run started: **Scheduled** (cron, including automatic retries), **Manual** (`php artisan job-scheduler:run --job=<code>`), **API**, or **Dependency** |
| **Processed / Failed** | How many records succeeded and how many failed |
| **Duration** | How long the run took |
| **Started At** | When the run began |

## Cancel Executions

You can cancel executions that are **Pending**, **Queued**, **Running**, or **Retrying**:

- **Cancel All Running** - button at the top of the **Execution History** list. Cancels every non-finished execution of every job.
- **Cancel Selected** - mass action on the selected rows of the list.
- **Cancel Execution** - button on the execution details page, shown only while that execution is not finished.

These actions need the **Execution History → Cancel** permission.

> [!WARNING]
> Cancelling only changes the execution record to **Cancelled**. It does not stop an import or export that is already processing, and an execution that is still waiting in the queue is not skipped when the worker picks it up. To stop a run that is processing, stop or restart the `job-scheduler` queue worker.

---

## View a Single Run

To see the details of a run, click the **eye icon** in the **Actions** column. The page shows:

- **Summary**: state, trigger, start/end time, duration and memory used
- **Row counts**: processed, failed and total rows, with a progress bar
- **Execution Logs**: each step of the run, from start to finish

![Execution details](./assets/history/execution-details.webp)
