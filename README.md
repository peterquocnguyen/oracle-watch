# oracle-watch

GitHub Actions job that resizes the existing Oracle Cloud ARM VM biblica (VM.Standard.A1.Flex,
ap-singapore-1) in place from 2 OCPU / 12 GB to 4 OCPU / 24 GB, retrying until there is capacity.
The VM reboots when a resize succeeds. The job never launches a second VM.
On success it opens an issue here and disables itself.

- Recovery: after an accepted resize the job watches the VM for up to 15 minutes. If the VM stays stopped for
  10 minutes, it sets the size back to 2 OCPU / 12 GB, opens an issue and disables itself. The bot cannot start the
  VM; the operator's own computer does that, whenever it is awake.
- Cost: Oracle's docs give 2 OCPU / 12 GB as Always Free; usage above it may be billed on
  Pay As You Go. Watch the first invoice and set a budget alert.
  https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Schedule: each run makes one attempt per minute for 25 minutes, then queues the next run; a half-hourly schedule restarts the chain if it breaks. Disable the workflow to stop.
- Secrets needed: OCI_USER, OCI_FINGERPRINT, OCI_TENANCY, OCI_KEY.
