# Journal

Newest entries at the bottom.

---

## Days 2 to 4 (Oct 16 to 18)

**What I did**
- Reviewed my site and fixed problems in it.
- Built a Python log detector that looks for suspicious events in AWS-style logs (root logins, logins without MFA, brute force, public buckets, logging turned off).
- Put the code on GitHub with a README, a licence and automatic tests (GitHub Actions).
- Published the site with GitHub Pages and linked the first lab card.

**What I learned**
- A repo is more than code: a README, a licence and passing tests make it look finished.
- Tests catch my own mistakes too. One test had the wrong expected number, and the detector was right.
- GitHub's website is enough to edit, rename and delete files when I'm starting out.

---

## Day 5 (Oct 19): Misconfiguration scan

**What I did**
- Installed Checkov, a tool that scans infrastructure code for security mistakes.
- Scanned TerraGoat, a Terraform project that is vulnerable on purpose. It is for practice and must never be deployed.
- Made a copy of `s3.tf` and fixed three problems in the `data` bucket: public access, missing encryption, missing versioning.

**Result**
- Before: 25 passed, 31 failed.
- After: 32 passed, 28 failed.

**What I learned**
- Edit a copy and leave the original alone, so I always have something to compare against.
- Check that a file really has content. An empty file made the scan print nothing, and `dir` showed its length was 0.
- One typo (`true1` instead of `true`) quietly switched off a fix. Re-scanning is how I caught it.
- Check which folder VS Code has open. Terminal commands run from that folder.
- Python 3.15 was too new for Checkov's helper packages, so I used `py -3.13`.
- Saving scan output to a file (`> after.txt`) makes it easy to pull out just the summary line.

**Next**
- Write up the lab in its own repo and update the Labs card on my site.

----

## Nov 8 to 16: Cloud audit alerts (AWS)

**What I did**
- Built an alert chain in AWS: CloudTrail records activity, an EventBridge rule spots risky S3 changes, and SNS emails me.
- The rule watches for a bucket being created, a bucket policy being changed, or public access protection being removed.
- Tested it by creating a bucket. The alert email arrived in about a minute and showed what happened, who did it, when, and from which IP address.
- Deleted the test buckets afterwards.

**Result**
- I could not find the first alert email, so I checked each link instead of guessing. The rule's Monitoring tab showed 1 matched event, 1 invocation and no failed invocations, and a manual test message from SNS reached my inbox. A second test bucket then produced the alert.

**What I learned**
- A detection pipeline is a chain. When it is silent, test each link in turn.
- The Monitoring graphs show the last week by default, so an older event looks like "No data" until the date range is widened.
- The newer EventBridge builder is drag and drop. The Advanced builder shows every setting, which is easier for a first rule.
- The alert email contains the account ID and IP address, so I redact them before sharing anything.
- My free-plan account does not support some services, such as Security Hub, so I check what is allowed before planning around it.

**Next**
- Scan and harden Terraform code for the same kind of resource.

---

## Nov 17: Terraform S3 scan

**What I did**
- Wrote a deliberately careless S3 bucket in Terraform, with a public-read ACL. It was never deployed to AWS.
- Scanned it with Checkov, fixed it in a copy, and scanned again.
- Fixed the public ACL, added a public access block and versioning, and encrypted the bucket with a KMS key that has a key policy.
- Published it as the repo terraform-s3-lab and added it to the Labs page.

**Result**
- Before: 6 passed, 8 failed.
- After: 16 passed, 4 failed.
- Left on purpose: access logging, event notifications, a lifecycle rule, and cross-region replication.

**What I learned**
- Fixing one problem can create a new finding. The KMS key fixed encryption, then failed its own check until it had a policy.
- A scan counts rules, not safety. A high pass count does not mean a bucket is secure.
- Check which file I am editing before I paste. I pasted the fix into the original once, and the unchanged scan numbers showed it.
- Check the file size after a change. An unexpectedly small file means something was overwritten.
- GitHub adds "(1)" to an uploaded file name when the same name already exists on my computer, so I rename it with the edit pencil.

**Next**
- Install Terraform and run validate and plan on the fixed file.
- Run the Checkov scan in GitHub Actions, like my other labs.
- ## Nov 18 – Dec 1: FleetLens significant stops

**What I built:** I added a "significant stops" feature to FleetLens, my fleet monitoring demo. It finds every time a truck stops, from GPS points, and shows it in three places: a playback timeline with a map, a report, and a fleet summary.

**How it works**
- A stop is found when the truck's speed stays at or under a small limit and its GPS position stays inside a small radius.
- Stops under 5 minutes are insignificant, 5 to 15 minutes are short, and over 15 minutes are significant. These limits can be changed.
- The report shows ten fields per stop: truck, device, trip date, location, start time, end time, duration, coordinates, trip reference and classification. It can be filtered and downloaded as Excel or PDF.
- It reads real exports from the tracking platform (CSV or Excel), and a second file of lock and unlock events, so I can see when a lock was opened during a stop.
- Stops get flags: night stop, long stop, unapproved place, lock opened. Places I approve (depots, fuel stations) are named and not flagged.
- A simulated customer screen shows how lock and unlock could work safely. Locking is always allowed. Unlocking is allowed when the truck is stopped inside an authorized zone, needs approval from the fleet team when it is not, and is blocked when the truck is moving or an alarm is active. Every command goes in a log.

**What I learned**
- Real exports are different from what is on screen. A title row sits above the headers, and the same field has different names in different reports. I test with real files early and match column names loosely.
- A feature that needs two files only works when both cover the same truck and the same day.
- The requirement document's own example did not add up (12/01 to 13/01 is not 50 minutes). I checked the example before building on it.
- A demo can show the workflow, but a real lock command has to come from the platform or its API. I wrote to the vendor to ask whether customers can do it themselves.
- When a file will not load, the error message on the page tells you what is wrong, so I read that first.

**Next:** try an export where the GPS file and the lock file cover the same truck and day, add approved places, and wait for the vendor's answer on customer lock and unlock.

## Dec 1-2, 2026: MFA on my AWS sign-in, and Checkov in GitHub Actions

**What I did**
- Turned on multi-factor authentication for my AWS sign-in with two different devices: a passkey/security key and an authenticator app. I set a recovery email too.
- Signed out and back in using the authenticator code, to prove the backup method works.
- Added a GitHub Actions workflow to my `terraform-s3-lab` repo that runs Checkov on the hardened Terraform on every push and pull request. I added a status badge and an "Automatic check" section to the README.

**What I learned**
- A second MFA device matters: if the one device is lost or reset, you can be locked out of the account.
- I should test the backup method, not only the first one.
- A green workflow run with `--soft-fail` proves nothing, because it stays green whatever Checkov finds. Read the "Passed checks" line in the log.
- `--skip-check` makes Checkov not run those checks at all, so the "Skipped" count stays at 0.
- The four findings I left on purpose are now skipped by name, so the run shows 16 passed and 0 failed, and any other finding is set up to fail it.
- The GitHub editor adds a `- ` when you press Enter or paste after a bullet line. A heading can turn into a bullet, so I check the Preview before committing.

**Not done yet**
- I did not run the on-purpose failing test (breaking one setting to watch the run turn red).

 ## Dec 8: IAM change alerts

Built an email alert for IAM changes (new users, roles, access keys, policy changes) in my AWS account. The free plan is locked to Stockholm (eu-north-1), and IAM events only reach EventBridge in us-east-1, so I used a multi-region CloudTrail trail with CloudWatch Logs, a metric filter, an alarm and the existing SNS topic. Tested by creating a test user: the alarm fired about 10 minutes later.

What I learned:
- A free-plan account can only use its home region, so design around that.
- A custom metric does not show up until the filter counts its first event, so create the alarm from the metric filter's Create alarm button.
- Treat missing data as good for alarms that only fire on rare events.
- It is slower than EventBridge (minutes, not seconds), and that is an honest trade-off.

Repo: [iam-change-alerts](https://github.com/twistedsol/iam-change-alerts)

Dec 10 update: wrote the same setup as Terraform (`terraform/main.tf` in the repo) and scanned it with Checkov. First scan: 3 passed, 3 failed (logs kept only 30 days, log group not encrypted, SNS topic not encrypted). I left all three on purpose and wrote the reason next to each resource with `#checkov:skip` comments. Rescan: 3 passed, 0 failed, 3 skipped.

What I learned:
- A skip comment inside the code still counts as "Skipped" in the report, unlike the `--skip-check` flag, which hides the check entirely.
- A CloudWatch alarm cannot publish to an SNS topic encrypted with the default AWS key. It needs a customer KMS key whose policy lets CloudWatch publish, so I did not turn it on without being able to test it.
- Run the scan from the project folder, or it picks up other Terraform files nearby.
- I have not run `terraform validate` or deployed it, and the README says so.
