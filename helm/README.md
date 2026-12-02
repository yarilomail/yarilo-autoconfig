# yarilo-autoconfig

The Helm chart of the mail client autoconfiguration of
[YariloMail](https://yarilomail.org): Thunderbird autoconfig and Outlook
Autodiscover, so a mail client finds the IMAP, POP3 and SMTP servers from the
address alone.

## Install

`config.imap_host` and `config.smtp_host` are required; the
[documentation](https://doc.yarilomail.org/latest/installation/autoconfig.html)
covers every value and the DNS records clients look up. Then:

```sh
helm install yarilo-autoconfig oci://ghcr.io/yarilomail/charts/yarilo-autoconfig \
  --version <version> -n mail -f my-values.yaml
```

## Verify the chart

Each released chart is signed with a keyless cosign signature issued to the
release workflow of this repository:

```sh
cosign verify ghcr.io/yarilomail/charts/yarilo-autoconfig:<version> \
  --certificate-identity https://github.com/yarilomail/yarilo-autoconfig/.github/workflows/ci.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## License

AGPL-3.0.
