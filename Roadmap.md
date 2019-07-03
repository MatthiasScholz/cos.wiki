# Overview
This page should give a rough overview of current ideas about the future development of this project.

# Future Releases

## Cleanup
- [v0.1.1](https://github.com/MatthiasScholz/cos/projects/1)
- update of core components ( nomad, consul, fabio )
- solving major issues

## Terraform 0.12 Migration
- migration from terraform 0.11.x to 0.12.x

### Hints
- https://www.terraform.io/upgrade-guides/0-12.html

  - `terraform 0.12checklist`

> if you upgrade all of your configurations to Terraform v0.11.14 first
> you can then perform v0.12 upgrades of individual configurations in any order,
> without breaking terraform_remote_state usage.

## Testing
- automate execution of examples
- static code analysis for terraform
- automatic verification of a working cluster

## Minimal COS
- 1 datacenter

## COS Base Layers: Monitoring and Logging
- nomad / consul / fabio metrics + alerts + dashboards
- aggregation of logs + dashboards

## Security
- COS UIs access management ( nomad, consul, fabio, grafana, kibana, ... )
