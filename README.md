# AWS Lightsail Least-Privilege IAM Policies

Practical, minimal AWS IAM policy templates for inspecting and operating **Amazon Lightsail** instances safely from the AWS CLI or mobile clients such as [Opskiff for iPhone & iPad](https://www.nicetoolhub.com/opskiff/).

Instead of attaching `AdministratorAccess` or broad `lightsail:*` wildcard permissions (which include irreversible actions like `lightsail:DeleteInstance` and `lightsail:DeleteInstanceSnapshot`), start with read-only visibility and grant specific operational actions only when needed.

## Policy Templates Included

| File | Purpose | Destructive Actions (`Delete*`) |
| --- | --- | --- |
| [`policies/lightsail-read-only.json`](policies/lightsail-read-only.json) | List instances, states, public/static IPs, open firewall ports, regions, blueprints, bundles, key pairs, and snapshots | **None** |
| [`policies/lightsail-operator-maintenance.json`](policies/lightsail-operator-maintenance.json) | Read-only visibility + create manual recovery snapshots (`CreateInstanceSnapshot`) and restart/start/stop instances (`RebootInstance`, `StartInstance`, `StopInstance`) | **None** |
| [`policies/lightsail-firewall-operator.json`](policies/lightsail-firewall-operator.json) | Read-only visibility + update Lightsail outer firewall port/CIDR rules (`OpenInstancePublicPorts`, `CloseInstancePublicPorts`, `PutInstancePublicPorts`) | **None** |

## Important Security Notes

1. **Prefer temporary STS credentials** (for example via AWS IAM Identity Center / `aws sts get-session-token` / `AssumeRole`) over long-lived IAM user keys whenever possible.
2. **Never use AWS root account access keys.**
3. **Lightsail IAM resource-level constraints**: Many Amazon Lightsail read/list actions require `"Resource": "*"`. Review the [official AWS Service Authorization Reference for Amazon Lightsail](https://docs.aws.amazon.com/service-authorization/latest/reference/list_lightsail.html) if you restrict write actions by instance ARN or request tags.
4. **Revocation**: Clearing saved keys in a client or CLI removes local storage only; always deactivate or expire compromised long-lived keys in AWS IAM.

## Verify Read-Only Access via AWS CLI

```sh
region="ap-southeast-1"

# 1. List instances and public/static IP status
aws lightsail get-instances --region "$region" \
  --query 'instances[].{Name:name,State:state.name,PublicIP:publicIpAddress,StaticIP:isStaticIp}' \
  --output table

# 2. Inspect effective outer firewall rules on a specific instance
aws lightsail get-instance-port-states --region "$region" --instance-name "api-sg-2" \
  --query 'portStates[].{Protocol:protocol,From:fromPort,To:toPort,IPv4:cidrs,IPv6:ipv6Cidrs}' \
  --output json

# 3. Verify available snapshots before a deployment or reboot
aws lightsail get-instance-snapshots --region "$region" \
  --query 'instanceSnapshots[].{Source:fromInstanceName,Snapshot:name,State:state,Created:createdAt}' \
  --output table
```

## Using with Opskiff on iPhone & iPad

These policies match the built-in permission checks and operational workflows in **[Opskiff](https://www.nicetoolhub.com/opskiff/)** ([App Store ID 6828043127](https://apps.apple.com/app/opskiff/id6828043127)), an independent iOS/iPadOS client dedicated to Amazon Lightsail (requests are signed locally on-device and sent directly to AWS over HTTPS):

- [Quick Start with Read-Only IAM Access](https://www.nicetoolhub.com/opskiff/guides/quick-start/)
- [Step-by-Step AWS Lightsail IAM Setup Guide](https://www.nicetoolhub.com/opskiff/guides/iam/)
- [Pre-Reboot Verification Walkthrough](https://www.nicetoolhub.com/opskiff/guides/reboot/)
- [Pre-Update Snapshot Backup Guide](https://www.nicetoolhub.com/opskiff/guides/snapshots/)
- [Restricting Lightsail Firewall Ports & CIDRs](https://www.nicetoolhub.com/opskiff/guides/firewall/)

## License

MIT License. Opskiff is an independent application by [NiceToolHub](https://www.nicetoolhub.com/) and is not affiliated with or endorsed by Amazon Web Services.
