---
title: "argus"
description: "AI-assisted diabetic retinopathy (dr) screening workspace: argus explores dr screening. dr is damage to the retina's blood vessels caused by diabetes, and is a leading cause of preventable blindness worldwide."

weight: 3
# wip: true
stack: ["pytorch", "neural-nets", "typescript", "strawberry-django/graphql", "python", "computer-vision"]
repo: "https://github.com/janymuong/argus"
---

## name

argus: a retinopathy screening workspace.

## synopsis

A workspace for retinopathy screening that uses computer vision.  
Ddiabetic retinopathy (dr) screening workspace: argus explores dr screening. diabetic retinopathy is damage to the retina's blood vessels caused by diabetes, and is a leading cause of preventable blindness worldwide. ai screening tools (cnns trained on retinal fundus photos) have shown they can match or exceed specialist-level accuracy at detecting it, which is why they're being deployed in regions with few ophthalmologists.

packaged in strawberry django, with rbac, and jwt authentication; the `predict` mutation accepts an image upload and is restricted server-side to clinicians.

what it does:

given a retinal fundus photo, argus predicts a dr severity grade:

| class | meaning |
|-------|---------|
| 0 | no dr |
| 1 | mild |
| 2 | moderate |
| 3 | severe |
| 4 | proliferative dr |

## architecture

```mermaid
flowchart LR
    app["mobile app<br/>expo, react native"] -->|"graphql upload + jwt"| api["django + strawberry<br/>patient, clinician, admin"]
    api -->|"clinician only"| inf["onnx runtime<br/>efficientnet-b0, exported from pytorch"]
    inf -->|"grade 0-4 + confidence"| api
    mcp["mcp server<br/>paper search + predict tool"] -.-> api
```
