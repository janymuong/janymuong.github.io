---
title: "aws-cfn-only-iac"
description: "AWS infrastructure described as code with CloudFormation, and as a way of deploying resources: the stacks, what they create, and how they get deployed."
weight: 8
# wip: true
stack: ["aws", "cloudformation", "shell", "infrastructure-as-code(iac)","load-balancing"]
repo: "https://github.com/janymuong/CloudFormation-only-IaC"

---

## name

aws-cfn-iac: AWS infrastructure described as code with CloudFormation.
Infrastructure as code on AWS is a way of deploying resources: the stacks, what they create, and how they get deployed.

![infrastructure diagram](/img/aws-iac.png)

the course's reference diagram. the template builds the network, load balancer and web servers; the database tier in the picture is not part of it.

## synopsis

Write CloudFormation code using this YAML template for building the cloud infrastructure, based on specification and/or requirements.

PARAMETERS FILE:
A JSON file for increasing the generic nature of the YAML code. For example, the JSON file contains a "ParameterKey" and "ParameterValue" which are effectively key-value pairs.

In YAML code, the syntax following the above, as in ${EnvironmentName} would be substituted with UdacityProject accordingly.

Bash scripts: 
create-stack.sh delete-stack.sh update-stack.sh

These are (reusable) helper scripts that can be used to create, delete, and update CloudFormation stacks.

## architecture

```mermaid
flowchart LR
    tpl["final-project-starter.yml<br/>the template"] --> cfn
    par["server-parameters.json<br/>names, cidrs, ami, size"] --> cfn
    sh["create / update / delete-stack.sh<br/>(aws cloudformation)"] --> cfn["cloudformation stack"]
    cfn --> net["network<br/>vpc, 2 public + 2 private subnets,<br/>internet gateway, 2 nat gateways"]
    cfn --> lb["application load balancer<br/>public subnets, http :80"]
    cfn --> web["auto scaling group<br/>3 to 5 apache servers, private subnets"]
    lb --> web
```
