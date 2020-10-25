Compatibility from a local Mac targeting [cicdenv](https://github.com/cicdenv/cicdenv).

## Packer
* https://www.packer.io/downloads
  * https://releases.hashicorp.com/packer/1.6.4/packer_1.6.4_darwin_amd64.zip
```bash
PACKER_RELEASES=https://releases.hashicorp.com/packer
PACKER_VERSION=1.6.4
PACKER_ARCHIVE=packer_${PACKER_VERSION}_darwin_amd64.zip
curl -sSL "${PACKER_RELEASES}/${PACKER_VERSION}/${PACKER_ARCHIVE}" \
  -o "${HOME}/Downloads/packer_${PACKER_VERSION}_darwin_amd64.zip"

unzip "${HOME}/Downloads/packer_${PACKER_VERSION}_darwin_amd64.zip"
sudo mv "${HOME}/Downloads/packer" "/usr/local/bin/packer-v${PACKER_VERSION}"
sudo ln -s "/usr/local/bin/packer-v${PACKER_VERSION}" "/usr/local/bin/packer"
```

## Modify template.pkr.hcl
```hcl
source "amazon-ebssurrogate" "source" {
  vpc_id    = "vpc-02a21181283427bf2"
  subnet_id = "subnet-03e510321c333830c"
  associate_public_ip_address = true
  ...
}
```
Save, reuse local working overrdes:
```bash
git stash push -m "cicdenv"

git stash list
git stash apply "stash@{0}"
```

## Build AMIs
```bash
AWS_PROFILE=admin-main make focal
```

## Launch Instances
```bash
subnet_id=subnet-03e510321c333830c
security_group_id=sg-01a505371adc66cf2
ssh_key=manual-testing

AWS_PROFILE=admin-main                         \
aws --region="us-west-2"                       \
  ec2 run-instances                            \
    --image-id=${image_id}                     \
    --instance-type=c5.large                   \
    --key-name=${ssh_key}                      \
    --subnet-id=${subnet_id}                   \
    --security-group-ids=${security_group_id}  \
    --associate-public-ip-addres
```
