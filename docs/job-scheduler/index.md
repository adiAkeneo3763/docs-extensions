# UnoPim Job Scheduler

Store Link: [View on Webkul Store](https://store.webkul.com/unopim-job-scheduler.html)

The **UnoPim Job Scheduler** runs your import and export jobs automatically. Set the schedule once, for example *every day at midnight*, and UnoPim runs the job at that time without anyone clicking **Run**.

<br>

<div align="center">
  <img src="./assets/intro-banner.png" alt="UnoPim Job Scheduler" width="100%" style="max-height:330px; object-fit:cover; border-radius:18px;" />
</div>

<br>

---

## How It Works

1. **Create** an import or export profile in **Data Transfer** (as usual).
2. **Schedule** it in **Job Scheduler**: choose when and how often it should run.
3. **Relax**: the job runs on its own. Check the results in **Execution History** and **Execution Logs**.

---

## Features

| Feature | What you get |
|---|---|
| **Automatic runs** | Import and export jobs run on a schedule |
| **Easy presets** | Hourly, Daily, Weekly, Monthly, or your own cron expression |
| **Recurring or One-Time** | Repeat a job, or run it only once |
| **Timezone support** | Jobs run at the right local time |
| **Max Retries** | Failed runs are retried automatically; set how many attempts a job gets |
| **Email alerts** | Get an email when a job completes successfully or fails |
| **History and logs** | See every run with row counts, duration and step-by-step logs |
| **Cancel Executions** | Mark queued or running executions as cancelled |
| **Role-based access** | Choose which users can create, run or cancel jobs |

---

## Requirements

| Requirement | Version |
|---|---|
| **UnoPim** | 3.0 or newer (tested on **3.1.3**) |
| **PHP** | 8.4.1 or newer |
| **Cron** | One server cron entry (see [Installation](./installation)) |
| **Queue worker** | Any queue driver: database, redis, sqs, and so on |
| **webkul/data-transfer** | Bundled with UnoPim core |

> [!NOTE]
> UnoPim 2.x installs must use Job Scheduler 1.1.x. Version 1.2.0 and later need UnoPim 3.x and PHP 8.4.


---

## Permissions

Access is controlled under **Settings → Roles**. The Job Scheduler permission tree is:

| Permission | Allows |
|---|---|
| **Job Scheduler → Scheduled Jobs** | View the scheduled job list |
| ↳ **Create** | Create scheduled jobs |
| ↳ **Edit** | Edit jobs and change their status (including the **Update Status** mass action) |
| ↳ **Job Execute** | Run Now and Dry Run (no button for these in the current admin UI) |
| ↳ **Delete** | Delete jobs, single or in bulk |
| **Job Scheduler → Execution History** | View execution history and execution details |
| ↳ **Cancel** | **Cancel Execution**, **Cancel Selected**, and **Cancel All Running** |
| **Job Scheduler → Execution Logs** | View execution logs |
