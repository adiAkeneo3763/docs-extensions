# Create a Scheduled Job

A scheduled job runs one of your existing UnoPim **Import** or **Export** profiles automatically, at the time you choose.

> **Before you start:** Create the import or export profile under **Data Transfer → Imports / Exports** first. The scheduler only lets you pick profiles that already exist.

---

## Step 1: Open the Scheduler

In the left sidebar, click **Job Scheduler → Scheduled Jobs**, then click **Create Scheduled Job**.

![Scheduled Jobs list](./assets/setup/scheduled-jobs.webp)

---

## Step 2: General Details

Tell the scheduler **which** job to run.

| Field | What to enter |
|---|---|
| **Name** | A clear name, e.g. `Daily Product Export` |
| **Code** | Filled in automatically from the name. Must be unique, max 100 characters. Used by `php artisan job-scheduler:run --job=<code>`. |
| **Type** | **Import** or **Export** |
| **Entity Type** | The data to process, e.g. **Products** or **Categories**. The list contains every importer or exporter registered in UnoPim, including those added by connectors. |
| **Job Instance** | The import or export profile to run |
| **Status → Active** | Keep it on so the job runs. Turn it off to pause the job without deleting it, and to mark this job's queued and running executions as **Cancelled**. |

![General details and status](./assets/setup/general-settings.webp)

---

## Step 3: Set the Schedule

Tell the scheduler **when** to run the job.

| Field | What to enter |
|---|---|
| **Preset Schedules** | Pick a ready-made timing, such as *Hourly*, *Daily at Midnight* or *Weekly on Monday*. To set your own, choose **Custom**. |
| **Cron Expression** | Filled in from the preset. With **Custom**, type your own (e.g. `0 6 * * *` = every day at 6 AM). Below the field, you'll see the time of the next run. |
| **Timezone** | The timezone the schedule follows |
| **Schedule Type** | **Recurring** runs again and again. **One-Time** runs only once. |

![Schedule settings](./assets/setup/schedule.webp)

> **Tip:** Not sure about cron? Pick a preset. Check the green line under the field: it shows when the job will run next.

Only standard 5-part expressions (`minute hour day month weekday`) are accepted. 6-part expressions with seconds and macros such as `@daily` are rejected.

**One-Time** jobs run at the next time the cron expression matches. When the run finishes the job is set to inactive. If the run throws an error, the job stays active and runs again at the next match.

---

## Step 4: Execution Settings (Optional)

The default values work for most stores. Change them only if you need to.

| Field | What it does |
|---|---|
| **Max Retries** | Total number of attempts, counting the first run (0-10, default 3). `3` means the first run plus up to 2 retries; `0` or `1` means no retry. |
| **Retry Delay (seconds)** | Base wait before a retry (0-3600, default 60). The delay doubles on each further retry: 60 s, 120 s, 240 s… |
| **Chunk Size** | Accepted values 10-5000 (default 100). Stored only; it is not applied to the import or export in the current version. The batch size comes from the UnoPim job instance. |
| **Timeout (seconds)** | Accepted values 60-86400 (default 3600). Stored only; it does not stop a run in the current version. The run time limit is the queue worker `--timeout`, see [Installation](./installation#step-5-start-the-queue-worker). |

> [!NOTE]
> A retry is scheduled only when the run throws an error (for example a missing job instance or a crash). If the UnoPim import or export itself finishes in a failed state, the execution is marked **Failed** but no retry is scheduled.

![Execution settings](./assets/setup/execution-settings.webp)

---

## Step 5: Notifications and Save

Enter an email address, then choose whether to get an email when a job **succeeds**, **fails**, or both. The address defaults to the email of the admin creating the job; leave it empty to send no email.

> [!NOTE]
> When either toggle is on, two extra emails are also sent for every run: one when it is queued and one when it starts running. Emails use UnoPim's mail settings (`MAIL_*` in `.env`) and are sent from the queue worker.

> [!WARNING]
> If the UnoPim import or export finishes in a failed state (for example invalid rows over the allowed limit), the email is sent through **Notify on Success** with the state `failed` in the subject. **Notify on Failure** alone does not cover that case.

![Notifications and Save](./assets/setup/notification.webp)

Then click **Save changes**. You are taken to the job's edit page. The scheduler will now run the job automatically at the defined time without any manual action.

From the **Scheduled Jobs** list you can edit or delete a job, delete jobs in bulk, or use the **Update Status** mass action to set several jobs active or inactive.

> [!NOTE]
> Jobs only run while the cron entry (`php artisan schedule:run`) and a `job-scheduler` queue worker are running. See [Installation](./installation#step-4-add-the-cron-entry).
