# oracle-watch

GitHub Actions job that asks Oracle Cloud for one new ARM VM, biblica-24 (VM.Standard.A1.Flex, 4 OCPU / 24 GB,
ap-singapore-1), until there is capacity. It never asks for a smaller size and never touches the existing VM biblica.
On success it opens an issue here and disables itself.

- At most one new VM: every attempt first checks that biblica-24 does not exist, runs never overlap, the
  account's quota has room for exactly one, and its fixed private address can be used only once.
- Cost: Oracle's docs give 1,500 OCPU hours and 9,000 GB hours a month as free, its price list 3,000 and 18,000.
  https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Schedule: each run makes one attempt per minute for 25 minutes, then queues the next run; cron-job.org and a
  half-hourly schedule restart the chain if it breaks. Disable the workflow to stop.
- Secrets needed: OCI_USER, OCI_FINGERPRINT, OCI_TENANCY, OCI_KEY, OCI_SUBNET, OCI_IMAGE, SSH_PUBKEY, USER_DATA, PRIVATE_IP.
