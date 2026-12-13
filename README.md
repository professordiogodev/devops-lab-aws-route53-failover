<p align="center"><img src="assets/banner.svg" alt="AWS Route 53: Fail Over Before Customers Notice" width="100%"></p>

| | |
|-|-|
| **Time** | 75-90 min |
| **Cost** | a few cents (two small servers, a hosted zone deleted the same day, two health checks) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2 configured for it, Python 3 and a terminal, curl |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** a web address points to one server, so when that server breaks the address breaks too. You make Route 53 watch the server and switch the address to a standby server by itself.

| You start with | You finish with |
|----------------|-----------------|
| two servers (primary and standby) and a name that only knows the primary | a health check and two failover records that switch on their own, your measured failover time, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=a7ac927e" width="300" alt="The health check marks the primary unhealthy and DNS starts answering with the secondary"></p>

At 03:12 on a Sunday the primary server's disk filled up, and every Clippy link was broken until someone woke up at 07:40. All links use one name, `app.<your domain>`. You set up failover so the name switches to the standby automatically, then you stop the primary on purpose and **measure** how long the switch really takes. You do not need to own a domain.

> [!IMPORTANT]
> **Your mission**
> - Create a public hosted zone and two failover records (primary and secondary) with a short TTL
> - Create an HTTP health check on the primary's `/healthz`, fast enough to matter
> - Stop the primary and measure how long the failover takes, then bring it back
> - Compute the real worst case from your own numbers
> - Tear it all down and prove it

**Time:** 75-90 min | **Cost:** a few cents (two small servers, a hosted zone deleted the same day, two health checks) | **You need:** an AWS administrator user, the AWS CLI v2 configured for it, Python 3, curl and a terminal. You do **not** need to own a domain.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **DNS record** | one line of the phone book: "this name points to this address" (an `A` record points to an IPv4 address) |
| **hosted zone** | the collection of records Route 53 holds for one domain |
| **TTL** | how many seconds a resolver may remember an answer before asking again |
| **health check** | Route 53 requests a URL from many places, every few seconds, to see if the server is alive |
| **failover** | when the health check fails, the name answers with the standby's address instead of the primary's |
| **Elastic IP** | a fixed public address you keep, even if the server stops |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Step 0 - Prepare

1. **Check your Region.** The servers are created in the Region your AWS CLI uses, and teardown looks in the same one. Run `aws configure get region`: it should print `us-east-1`. If it prints something else (or nothing), run `aws configure set region us-east-1` first. (Route 53 itself is global: only the two servers live in a Region.)
2. **Fork** this repository, clone it, and launch the two servers:

```bash
./setup.sh
```

Run it **without** `sudo`.

You get a **primary** and a **secondary** Clippy server, each with an **Elastic IP** (so a stop and start does not change its address), your **handle** (your IAM user name, shortened: everyone on the course shares one AWS account, so every name and tag carries it) and the exact name your hosted zone must have. Never touch a resource that carries someone else's handle. The `version` field of `http://<ip>/healthz` says which server answered. Wait two minutes for Clippy to install.

Keep the output of `setup.sh` open or copy it: it holds the two addresses and the zone name you will need in every step. Print your handle into a variable too, so you can paste commands as they are:

```bash
H=$(bash .lab/handle.sh); echo $H
```

> [!NOTE]
> **Think** Why does the standby run all the time, costing money, instead of being started when the primary fails? What would a cold standby cost you in failover time?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Step 1 - The zone and the health check

<p align="center"><img src="assets/gifs/recon.gif?v=e9e1624e" width="640" alt="Terminal: two servers with fixed Elastic IPs and the primary answering its own health endpoint, before any DNS exists"></p>

1. Create a **public hosted zone** with the name `setup.sh` printed (`lab-<handle>-<account id>.clippylab.net`). You do not own `clippylab.net` and you do not need to: the zone answers questions asked directly to Route 53, which is all this lab does. Tag the zone `lab = aws-route53-failover` and `student = <handle>`.

```bash
aws route53 create-hosted-zone --name lab-<handle>-<account>.clippylab.net --caller-reference lab-$(date +%s)
```

   (Console: **Route 53 > Hosted zones > Create hosted zone**, type **Public hosted zone**. Copy the **Hosted zone ID** shown on the zone's page, you need it as `<zone id>` below. From the CLI: `aws route53 list-hosted-zones --query "HostedZones[?contains(Name,'$H')].[Id,Name]" --output text`; the id is the part after `/hostedzone/`.)

2. Create a **health check** on the primary's Elastic IP: type HTTP, port 80, path `/healthz`, **request interval 10 seconds**, **failure threshold 2**. Tag it `lab = aws-route53-failover` and `student = <handle>` (use `aws route53 change-tags-for-resource --resource-type healthcheck`). Wait until `aws route53 get-health-check-status` says `Success`.

<details>
<summary>Show the CLI command for the health check</summary>

```bash
aws route53 create-health-check --caller-reference hc-$(date +%s) \
  --health-check-config 'IPAddress=<primary IP>,Port=80,Type=HTTP,ResourcePath=/healthz,RequestInterval=10,FailureThreshold=2'
```

It prints an `Id`. The status command is `aws route53 get-health-check-status --health-check-id <Id>`.

</details>

> [!NOTE]
> **Think** Route 53 checks from many places around the world, not from one. Why is that better than one checker, and what does it mean for the security group of the primary?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Step 2 - The two records

Create two `A` records for `app.<zone>` in one change batch (a JSON file):

| SetIdentifier | Failover | Value | TTL | Health check |
|---------------|----------|-------|-----|--------------|
| `primary` | `PRIMARY` | the primary's Elastic IP | **30** | yours |
| `secondary` | `SECONDARY` | the secondary's Elastic IP | **30** | none |

<details>
<summary>Show the shape of the change batch</summary>

Save as `records.json` (fill in the zone name, the two addresses and the health check `Id`), then run `aws route53 change-resource-record-sets --hosted-zone-id <zone id> --change-batch file://records.json`:

```json
{ "Changes": [
  { "Action": "CREATE", "ResourceRecordSet": {
      "Name": "app.<zone>", "Type": "A", "SetIdentifier": "primary", "Failover": "PRIMARY",
      "TTL": 30, "ResourceRecords": [ { "Value": "<primary IP>" } ], "HealthCheckId": "<health check Id>" } },
  { "Action": "CREATE", "ResourceRecordSet": {
      "Name": "app.<zone>", "Type": "A", "SetIdentifier": "secondary", "Failover": "SECONDARY",
      "TTL": 30, "ResourceRecords": [ { "Value": "<secondary IP>" } ] } }
] }
```

</details>

Console: open your hosted zone, click **Create record**, then **Switch to wizard** (the default is *quick create*, which has no routing policies), choose **Failover** and **Next**. When you create the hosted zone in the console, leave **Tier** on **Standard**. The CLI route is the one the checker reads, so use it for the final result.

Ask Route 53 what it answers, as a resolver would:

```bash
aws route53 test-dns-answer --hosted-zone-id <zone id> --record-name app.<zone> --record-type A
```

The answer is the primary's address.

> [!NOTE]
> **Think** The record has a TTL of 30 seconds. A resolver that already looked the name up keeps its answer for that long. Which two numbers add up to the worst case a customer can experience? Write the formula and compute it for your settings.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Step 3 - Pull the plug

In one terminal, ask Route 53 every five seconds what it answers:

```bash
while true; do date +%T; aws route53 test-dns-answer --hosted-zone-id <zone id> --record-name app.<zone> --record-type A --query 'RecordData[0]' --output text; sleep 5; done
```

Keep that loop running and open **a second terminal** (so the first keeps printing). In it, **stop the primary server**: in the console go to **EC2 > Instances**, tick the instance named `clippy-primary-<handle>`, then **Instance state > Stop instance**. Or from the CLI:

```bash
PID=$(aws ec2 describe-instances --filters Name=tag:student,Values=$H Name=tag:Role,Values=primary Name=instance-state-name,Values=running --query 'Reservations[].Instances[].InstanceId' --output text)
aws ec2 stop-instances --instance-ids $PID
```

Go back to the first terminal and watch. Start the clock when you press Enter on the stop command. Write down how many seconds passed until the answer changed to the secondary's address. Then **start the primary again** (`aws ec2 start-instances --instance-ids $PID`, or **Instance state > Start instance**) and watch the answer return. The primary keeps its Elastic IP, so nothing else needs fixing.

Look at the health check status while it fails and while it recovers:

```bash
aws route53 get-health-check-status --health-check-id <id> --query 'HealthCheckObservations[].[Region,StatusReport.Status]' --output text
```

> [!NOTE]
> **Think** Which of the three DNS timers matters most to your customers: the check interval, the failure threshold or the TTL? What would you change to halve the failover time, and what would it cost (money, false alarms)?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Step 4 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=e3888754" width="640" alt="Terminal: with the primary stopped, Route 53 answers with the secondary address and the checker passes 11 of 11, including the healthy-to-unhealthy transition"></p>

```bash
./verify.sh
```

It reads your zone, both records, the health check settings and **asks Route 53 what it answers right now**, and with the health check's CloudWatch history it confirms that the primary really went from healthy to unhealthy (CloudWatch can take three to five minutes to show it). Fix what is red and run it again until it ends with **ALL CHECKS PASSED**. Leave the primary running when you run it.

> [!TIP]
> **Stuck?** The health check never turns healthy: the security group on the servers must allow port 80 from anywhere (Route 53 checkers are many addresses) and Clippy needs two minutes. `test-dns-answer` answers the secondary while the primary runs: the health check is not `Success` yet, or it checks the wrong IP. The "went unhealthy" check is red: you did not stop the primary after the check was healthy, or CloudWatch has not caught up.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=8bd23c59" width="640" alt="Terminal: teardown deletes the zone, health check, servers, Elastic IPs and security group, then verify-teardown prints TEARDOWN VERIFIED 5 of 5"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It deletes the records, the health checks, the hosted zone and the servers. Then run `./verify-teardown.sh`.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `notes.md` with your commands and what you saw (optional)

**Questions to answer**

1. Stop the primary and paste the answers of `aws route53 test-dns-answer` before and after. How long did the change take and what decided it?
2. What does the record TTL do to the clients that already looked the name up? Which two numbers add up to the real worst case?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
