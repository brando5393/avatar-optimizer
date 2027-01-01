# picperfecto is parked (since 2027-01-01)

The site was never launched: picperfecto.com had no web address record, and the
contact form's Turnstile secret had never been read. To stop paying for unused
resources, these were removed on 2027-01-01 from AWS account 899111410433
(us-east-1):

| What | Action | Can it be undone? |
| --- | --- | --- |
| Secret `picperfecto/turnstile-secret-key` | Scheduled for deletion, 30-day recovery window | Yes, until about 2027-01-31: Secrets Manager console, the secret, "Cancel deletion" |
| KMS key `alias/picperfecto-secrets` (`f95b1caf-668c-4f99-953a-0892fd4f48b4`) | Scheduled for deletion, 30-day waiting period | Yes, until about 2027-01-31: KMS console, the key, "Cancel key deletion", then re-enable it |
| Route 53 hosted zone for picperfecto.com (`Z06376742T1BU4DRI8T25`) | Deleted, with its six SES records | Recreate the zone and the records below, then point the domain's name servers at the new zone |
| Domain picperfecto.com | Auto-renew turned off | Turn auto-renew back on before the domain expires on 2027-04-15 |

Still in place and free of charge: the `PicPerfectoContactStack` and `CDKToolkit`
stacks, the contact-form Lambda (its Turnstile check fails without the secret),
the IAM policy `picperfecto-turnstile-secret-read`, the SES identity for
picperfecto.com, and the `picperfecto-monthly-budget` budget.

## Records that were in the hosted zone

These are the SES sending records (DKIM, DMARC and the custom MAIL FROM domain
`mail.picperfecto.com`). Recreate them as they were:

| Name | Type | Value |
| --- | --- | --- |
| `_dmarc.picperfecto.com` | TXT | `"v=DMARC1; p=none;"` |
| `aixgpunzykgp2muvxp5okcrqcvfgk5i4._domainkey.picperfecto.com` | CNAME | `aixgpunzykgp2muvxp5okcrqcvfgk5i4.dkim.amazonses.com` |
| `cucefrvyrf5g4j6akzievrwucrmjpcw5._domainkey.picperfecto.com` | CNAME | `cucefrvyrf5g4j6akzievrwucrmjpcw5.dkim.amazonses.com` |
| `fhlq267dy3pqqpsh5v2vhp52ilmwuykd._domainkey.picperfecto.com` | CNAME | `fhlq267dy3pqqpsh5v2vhp52ilmwuykd.dkim.amazonses.com` |
| `mail.picperfecto.com` | MX | `10 feedback-smtp.us-east-1.amazonses.com` |
| `mail.picperfecto.com` | TXT | `"v=spf1 include:amazonses.com ~all"` |

## Before deploying again

The deployed `PicPerfectoContactStack` was created on 2026-09-04, before
`PicPerfectoCoreStack` existed in this repo. The current CDK app hands the
contact stack its rate-limit table from the core stack, so
`cdk deploy PicPerfectoContactStack` would also create the core stack (buckets,
tables, queue). Run `cdk diff` first and decide deliberately. A new Turnstile
secret is also needed if the old one has been deleted; the old key can be
encrypted with the AWS managed key `aws/secretsmanager` instead of a customer
managed key, which has a monthly fee.
