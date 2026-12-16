# Installation

You need terminal access to your UnoPim server.

---

## Step 1: Add the Package

Copy the extension to:

```
packages/Webkul/JobScheduler/
```

In your root `composer.json`, add this under `autoload → psr-4`:

```json
"Webkul\\JobScheduler\\": "packages/Webkul/JobScheduler/src"
```

---

## Step 2: Register the Providers

In `bootstrap/providers.php`, add:

```php
Webkul\JobScheduler\Providers\JobSchedulerServiceProvider::class,
```

In `config/concord.php`, add this to the `modules` array:

```php
Webkul\JobScheduler\Providers\ModuleServiceProvider::class,
```

---

## Step 3: Run the Installer

```bash
composer dump-autoload
php artisan job-scheduler:install
```

This creates the database tables the scheduler needs.

---

## Step 4: Add the Cron Entry

Open the crontab with `crontab -e` and add **one** line. Replace the path with your UnoPim folder:

```bash
* * * * * cd /path/to/unopim && php artisan schedule:run >> /dev/null 2>&1
```

This checks every minute whether a job is due. You don't need a separate cron line for each job.

---

## Step 5: Start the Queue Worker

Scheduled jobs run on the `job-scheduler` queue, so a worker must be running:

```bash
php artisan queue:work --queue=job-scheduler,default
```

> **Production tip:** Run the worker with **Supervisor** so it restarts automatically after a crash or a server reboot:
>
> ```ini
> [program:job-scheduler-worker]
> command=php /path/to/unopim/artisan queue:work --queue=job-scheduler --sleep=3 --timeout=7200 --max-time=3600
> autostart=true
> autorestart=true
> numprocs=2
> stdout_logfile=/path/to/unopim/storage/logs/job-scheduler-worker.log
> ```
>
> Then run `sudo supervisorctl reread && sudo supervisorctl update`.

> [!WARNING]
> The whole UnoPim import or export runs inside the `job-scheduler` worker. Without `--timeout`, `queue:work` uses its 60-second default and long exports are killed. Keep `--timeout` lower than `retry_after` of your queue connection (`DB_QUEUE_RETRY_AFTER` or `REDIS_QUEUE_RETRY_AFTER` in `.env`, default `90`), otherwise Laravel releases the job again while it is still running and marks it failed. After changing `.env`, run `php artisan optimize:clear` and `php artisan queue:restart`.

> [!NOTE]
> Retries are not controlled by the worker `--tries` flag. Each run is attempted once by the worker; the job's **Max Retries** and **Retry Delay** settings decide the retries. See [Execution Settings](./setup#step-4-execution-settings-optional).

> [!TIP]
> After updating the extension code, run `php artisan queue:restart` so running workers load the new code. Changes to scheduled jobs made in the admin panel do not need a restart; `schedule:run` reads them from the database every minute.

---

## Artisan Commands

| Command | Purpose |
|---|---|
| `php artisan job-scheduler:install` | Runs the Job Scheduler migrations. |
| `php artisan job-scheduler:run --list` | Lists active, non-paused scheduled jobs with their next run time. |
| `php artisan job-scheduler:run --job=<code>` | Dispatches one job by its **Code** right now. Add `--dry-run` to only print what would be dispatched. |
| `php artisan job-scheduler:health` | Shows job and execution counts, including executions stuck in **Running** for more than 2 hours. |
| `php artisan job-scheduler:health --fix` | Dispatches a cleanup job that marks those stuck executions as **Timed Out**. It runs on the default queue, so a default queue worker must be running. |
| `php artisan job-scheduler:cleanup` | Deletes logs and finished executions older than 30 days. Options: `--days=N`, `--logs-only`, `--dry-run`. |

> [!NOTE]
> `job-scheduler:cleanup` and `job-scheduler:health --fix` are not scheduled automatically. Run them by hand or add them to your own cron.

---

## Check the Installation

Log in to UnoPim. You should see **Job Scheduler** in the left sidebar, with **Scheduled Jobs**, **Execution History** and **Execution Logs** under it.

![Job Scheduler menu](./assets/setup/scheduled-jobs.webp)

**Next:** [Create your first scheduled job →](./setup)
