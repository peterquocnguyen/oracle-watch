# oracle-watch

GitHub Actions job that tries to launch an Oracle Cloud Always Free ARM VM
(VM.Standard.A1.Flex, ap-singapore-1) until there is capacity: 4 OCPU / 24 GB. If the VM biblica
already exists at 2 OCPU / 12 GB, it is resized in place to 4 / 24 (may reboot).
On success it opens an issue here and disables itself.

- Cost: Oracle's docs give 2 OCPU / 12 GB as Always Free; usage above it may be billed on
  Pay As You Go. Watch the first invoice and set a budget alert.
  https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Schedule: cron-job.org triggers every 5 minutes; each run loops one attempt per minute for 25 minutes (runs queue, one at a time).
- Secrets needed: OCI_USER, OCI_FINGERPRINT, OCI_TENANCY, OCI_KEY, OCI_SUBNET, OCI_IMAGE, SSH_PUBKEY.
