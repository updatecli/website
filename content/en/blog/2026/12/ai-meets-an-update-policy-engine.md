---
title: "AI meets an update policy engine"
description: "Why I pair AI agents with Updatecli to find and update outdated information in Git repositories, and the AI skill I built for it."
date: 2026-12-11T00:00:00+00:00
Draft: false
weight: 50
images: []
contributors: ["olblak"]
---

The need for automation is higher than ever. The rise of AI puts pressure on projects to adapt rapidly, but at
the same time the same challenges are still there. Among those challenges, there is one that particularly interests me.

**How do we find everything in a Git repository that is going out of date, and keep it current?**

Over the years, different tools have tried to answer this question. Tools like Renovate or Dependabot can automatically detect outdated dependencies, custom scripts have been written forever to handle various kinds of updates, and yet we are still puzzled by the same challenge in 2026.

I've been working on Updatecli for a few years now to help me maintain my Git repositories and handle complex update scenarios.
[Updatecli](https://www.updatecli.io) is an open source declarative dependency manager. It reads a manifest that describes where a value comes from and which files contain it, then keeps those files up to date, for example by opening pull requests.

## Can AI just do it?

But now that we have AI, it offers impressive capabilities: it's fast and often right.

Could we just let it solve this problem of automatically updating outdated information in Git repositories?

As of today, my observation is: yes, no, it depends.

Depending on the model, it can even suggest creative solutions, but I am also facing three major limitations:

1. AI is non-deterministic: ask it the same question three times and you'll get three different answers. That's fine when I review the answer once, but not for something that runs every night without anyone looking at it. And when it comes to versions, I need the exact one, not a plausible one.
2. AI costs money every time it runs. Every request is measured in tokens, and the cost of those tokens depends on the model used. Cheaper models tend to be dumb, which forces me to ask the same prompt multiple times until I get the information I need. Asking an agent to check all my repositories every day adds up quickly.
3. AI doesn't know everything. It queries APIs and runs CLIs to retrieve information, the same way we were doing it long before AI became what it is today. It can do that on every run, but then it has to work out the same logic again and again.

## AI writes the automation, Updatecli runs it

I reached the conclusion that combining AI agents with existing CLI tools is the most reliable way I've found to answer my question.

> The AI agent writes the automation once, and Updatecli runs it every day.

Updatecli does what it does well: interacting with third-party APIs to retrieve various information in a deterministic way, and the result is a pull request I can review.

Bonus point: it doesn't burn tokens every time it runs. I only pay for AI when a manifest is written or changed, not on every update.

So I use an AI agent to analyse my Git repositories and suggest and maintain Updatecli manifests, and Updatecli checks what the agent writes with a dry run.
This combines the two worlds.

```kroki {type=mermaid alt="Flow diagram: once, with AI, an AI agent writes Updatecli manifests and checks them with a dry run. Every day in CI, Updatecli reads versions from registries, GitHub and other APIs and opens a pull request for review."}
%%{init: {"theme": "base", "flowchart": {"curve": "basis", "padding": 14, "htmlLabels": false}, "themeVariables": {"fontFamily": "arial", "fontSize": "15px", "lineColor": "#8c96a3", "textColor": "#5b6573", "edgeLabelBackground": "#f4f9ff", "clusterBkg": "#f4f9ff", "clusterBorder": "#b9c7d6", "titleColor": "#1b1f24"}, "themeCSS": "text, span, p { font-family: Arial, Helvetica, sans-serif !important; } .edgeLabel rect, .labelBkg { fill: #f4f9ff !important; opacity: 1 !important; }"}}%%
flowchart LR
  subgraph once["Once, with AI"]
    direction TB
    agent{{"AI agent<br/>scan · add · audit"}}
    manifest@{ shape: doc, label: "Updatecli<br/>manifests" }
    agent -->|writes| manifest
    manifest -.->|dry run| agent
  end
  subgraph daily["Every day in CI, deterministic"]
    direction TB
    apis[("Registries, GitHub<br/>and other APIs")]
    updatecli(["Updatecli"])
    pr(["Pull request<br/>I review"])
    apis -->|versions| updatecli
    updatecli ==>|opens| pr
  end
  once ==>|runs| daily
  classDef ai fill:#0e6e99,stroke:#0a5575,color:#ffffff
  classDef file fill:#ffffff,stroke:#0e6e99,color:#1b1f24
  classDef engine fill:#0b7a55,stroke:#095e42,color:#ffffff,font-weight:bold
  classDef ext fill:#ffffff,stroke:#8c96a3,color:#1b1f24
  classDef review fill:#ffc857,stroke:#915806,color:#1b1f24,font-weight:bold
  class agent ai
  class manifest file
  class updatecli engine
  class apis ext
  class pr review
```

## An AI skill for Updatecli

In that context, I took a few days to experiment and built an AI skill for Updatecli: [updatecli/skills](https://github.com/updatecli/skills).
It follows the open [Agent Skills](https://agentskills.io/specification) format, so you can use it with any AI agent that supports that format.

### Scan: what could go out of date?

The first command I wanted my AI agent to support is **scan**. It looks for any information in a Git repository that could become obsolete today or tomorrow.

For this, the AI agent reads the files in my Git repository, skipping the ones that can't hold such information, like generated code, lock files and test fixtures. For each value it finds, I want to know how critical and outdated it could be, with a rating from 1 to 5, where 5 means critical.

I also want to know how the information is usually updated, either manually or by a tool such as an Updatecli pipeline, Dependabot, or Renovate. The agent works that out from the repository configuration, and it also tells me when two tools update the same value.
When the Git history is available, the agent looks at who changed each value over the last year. It asks me once which accounts my update tools commit as, so it can spot the values I keep updating by hand.

Everything is saved in `updatecli/scan.yaml`, and nothing else is modified in my repository. Then I can use the **add** command to work through that list, starting with the most critical information, and the agent writes the Updatecli pipeline for each of them.

I tried it on [k3s](https://github.com/k3s-io/k3s). The scan read about 300 of its 678 files and found 32 values that could go stale, 21 of them not covered by anything.
The two rated 5 are the containerd fork and runc, both shipped in the k3s binary. It also noticed that kine had been bumped by hand the week before. A few of the items it found:

| Item | Rating | What | Why it matters |
| --- | --- | --- | --- |
| containerd-k3s-fork | 5 | containerd fork v2.3.8-k3s1 in go.mod | Container runtime inside the k3s binary; security fixes land here |
| runc | 5 | runc v1.6.0 in go.mod | Shipped in the binary; has a history of container-escape CVEs |
| kine | 4 | kine v0.17.9 in go.mod | Bumped by hand last week |
| traefik-chart | 4 | traefik and traefik-crd charts | The image gets bumped daily but the chart doesn't |
| xx-cross-compile | 3 | tonistiigi/xx:1.6.1 in the Dockerfile | It's in an ARG, so Dependabot doesn't see it |

<details><summary>Scan example on github.com/k3s-io/k3s</summary>

Updatecli is used on the k3s project, but I only ran this skill on it for testing.

```text
I scanned the repository and saved 32 items to updatecli/scan.yaml. Nothing else in the repository was changed.

Summary

- I read about 300 of the 678 tracked files. I skipped Go source, go.sum, the test YAML fixtures, docs prose with example versions, and tests/fixtures.
- The repository has no compose file. It runs 9 pipelines from updatecli/updatecli.d on a schedule, plus manual.d/k3s-io-kubernetes.yaml, which only runs when someone starts it. Dependabot covers GitHub Actions in workflows and FROM lines in Dockerfiles.
- Items: 21 uncovered, 4 report-only, 7 covered.
  - Uncovered by rating: 5 → 2, 4 → 12, 3 → 6, 1 → 1.

To cover

┌───────────────────────────────┬────────┬───────────────────────────────────────┬──────────────────────────────────┬───────────────────────────────┬───────────────────────────────────┐
│              Id               │ Rating │               Pinned in               │               What               │            Source             │          Why it matters           │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ containerd-k3s-fork           │ 5      │ go.mod:11                             │ containerd fork v2.3.8-k3s1      │ gittag k3s-io/containerd      │ Container runtime inside the k3s  │
│                               │        │                                       │                                  │                               │ binary; security fixes land here  │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ runc                          │ 5      │ go.mod:19                             │ runc v1.6.0                      │ githubrelease                 │ Shipped in the binary; has a      │
│                               │        │                                       │                                  │ opencontainers/runc           │ history of container-escape CVEs  │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ busybox-image                 │ 4      │ manifests/local-storage.yaml,         │ mirrored-library-busybox:1.38.0  │ dockerimage                   │ The local-path-provisioner        │
│                               │        │ image-list.txt                        │                                  │                               │ pipeline doesn't update it        │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ cni-plugins                   │ 4      │ scripts/version.sh:59-60              │ VERSION_CNIPLUGINS,              │ gittag rancher/plugins,       │ Bundled binaries, same pattern as │
│                               │        │                                       │ VERSION_FLANNEL_PLUGIN           │ flannel-io/cni-plugin         │  the covered VERSION_ROOT         │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ etcd-k3s-fork                 │ 4      │ go.mod:31                             │ etcd fork v3.7.4-k3s1            │ gittag k3s-io/etcd            │ Embedded datastore                │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ gateway-api-crd-chart         │ 4      │ manifests/gateway-api-crd.yaml        │ chart 1.7.1                      │ helmchart (k3s-charts)        │ Packaged CRDs                     │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│                               │        │                                       │                                  │                               │ That pipeline reads Dockerfile    │
│ golang-alpine-main-dockerfile │ 4      │ Dockerfile:1                          │ -alpine3.24 suffix               │ extend golang-alpine.yaml     │ but only writes Dockerfile.test   │
│                               │        │                                       │                                  │                               │ and Dockerfile.manifest           │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ go-modules                    │ 4      │ go.mod                                │ 234 requires                     │ autodiscovery/golang with     │ No updater covers gomod           │
│                               │        │                                       │                                  │ ignores                       │                                   │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ k3s-io-go-forks               │ 4      │ go.mod:7,9,72                         │ cri-dockerd, kube-router,        │ gittag on each fork           │ Shipped in the binary             │
│                               │        │                                       │ cri-tools forks                  │                               │                                   │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ kine                          │ 4      │ go.mod:108                            │ kine v0.17.9                     │ githubrelease, same pattern   │ Bumped by hand last week          │
│                               │        │                                       │                                  │ as flannel.yaml               │                                   │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ pause-image                   │ 4      │ pkg/cli/cmds/agent.go:163,            │ mirrored-pause:3.10.2            │ dockerimage                   │ Runs on every node; must match    │
│                               │        │ image-list.txt                        │                                  │                               │ the airgap image list             │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ traefik-chart                 │ 4      │ manifests/traefik.yaml:10,20          │ traefik + traefik-crd charts     │ helmchart (k3s-charts)        │ The image gets bumped daily but   │
│                               │        │                                       │                                  │                               │ the chart doesn't                 │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ composite-action-pins         │ 4      │ .github/actions/setup-go/action.yaml  │ actions/setup-go, actions/cache  │ autodiscovery/githubaction    │ Dependabot with / doesn't read    │
│                               │        │                                       │                                  │                               │ .github/actions/*                 │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ golangci-lint                 │ 4      │ validate.yaml:65,72                   │ v2.13                            │ policy                        │ Lint gate on every PR             │
│                               │        │                                       │                                  │ golangci-lint/githubaction    │                                   │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ docker-engine-ci              │ 3      │ 5 workflows, 7 pins                   │ type=image,tag=29                │ dockerimage                   │ The pins must stay equal          │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ goimports                     │ 3      │ Dockerfile:39                         │ gopls/v0.20.0                    │ gittag golang/tools           │ Dev tool                          │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ govulncheck                   │ 3      │ govulncheck.yml:22                    │ v1.1.4                           │ golang/module                 │ Scanner falls behind              │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ integration-test-image        │ 3      │ tests/integration/Dockerfile.test     │ golang:buster, ginkgo v2.17.1    │ go.mod versions               │ Buster is end-of-life; ginkgo is  │
│                               │        │                                       │                                  │                               │ 17 minors behind go.mod           │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ vagrant                       │ 3      │ vagrant-setup action                  │ vagrant=2.4.1-1                  │ githubrelease                 │ E2E and install tests depend on   │
│                               │        │                                       │                                  │ hashicorp/vagrant             │ it                                │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ xx-cross-compile              │ 3      │ Dockerfile:2                          │ tonistiigi/xx:1.6.1              │ dockerimage                   │ It's in an ARG, so Dependabot     │
│                               │        │                                       │                                  │                               │ doesn't see it                    │
├───────────────────────────────┼────────┼───────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┼───────────────────────────────────┤
│ perf-tests                    │ 1      │ tests/perf                            │ terraform module 3.0.0, k3s      │ unknown                       │ Looks abandoned                   │
│                               │        │                                       │ v1.0.0                           │                               │                                   │
└───────────────────────────────┴────────┴───────────────────────────────────────┴──────────────────────────────────┴───────────────────────────────┴───────────────────────────────────┘

Report only

- updatecli-release-branches (4): both Updatecli workflows list main and release-1.35 to 1.37. A new release branch gets no automated bumps until someone adds it to both lists.
- vagrant-boxes (3): opensuse/Leap-15.6 (btrfs e2e) reached end of life in 2026. bento/rockylinux-8 should be checked too.
- channel-stable (2): channel.yaml stable is v1.37.3+k3s1. Promoting a version is a release decision.
- runner-images (2): ubuntu-24.04 runners. Check again once 26.04 runners are generally available.

Already covered

- pipelineid k3s-io: klipper-lb, klipper-helm + helm-controller, and k3s-root with its checksums.
- pipelineid addons: coredns, metrics-server, local-path-provisioner and the Traefik image.
- pipelineid other: flannel, and the golang-alpine suffix in Dockerfile.test and Dockerfile.manifest.
- manual.d/k3s-io-kubernetes.yaml: the Kubernetes fork, k8s.io modules and the Go toolchain (go.mod plus three Dockerfiles). Go patch releases only land when someone runs this workflow by hand, so security fixes in Go wait for a manual trigger.
- Dependabot: workflow uses: pins (monthly, patch updates ignored), plus the alpine:3.24 and ubuntu:26.04 FROM images.

Other things I found

- Dependabot points at missing folders: .github/dependabot.yml lists /conformance and /tests/terraform, and neither exists anymore.
- The Go-version step in validate.yaml sets nothing: it reads VERSION_GOLANG from scripts/version.sh, and that variable isn't defined. GOTOOLCHAIN ends up empty, so setup-go silently falls back to go.mod.

Questions

1. Does https://k3s.io/k3s-charts serve a Helm index.yaml? If not, should the chart source read k3s-io/k3s-charts on GitHub instead?
2. Are the cri-dockerd, kube-router and cri-tools forks bumped on a schedule, or only with a Kubernetes minor upgrade?
3. Is tests/perf still used? If not, I'll mark it excluded.

The scan file is a working list. Committing it is up to you; if you do, reviewers can see what's left to cover.

I'd start with the two rated 5, containerd-k3s-fork and runc. After those, the quick wins are pause-image, busybox-image and golang-alpine-main-dockerfile: each is a small change in the style of the existing updatecli.d pipelines. Want me to run add on these five?
```

</details>

### Audit: reviewing my Updatecli manifests

The second task I wanted my AI agent to handle is reviewing my Updatecli manifests. Updatecli gives a lot of freedom to project maintainers, but it can also be used
in a very complicated way. The skill suggests some conventions to make the best of Updatecli. Obviously those conventions mostly cover the basics. An Updatecli update pipeline can be as complex as your project needs.

This is where the **audit** command comes in. It validates my manifests and runs Updatecli in dry run mode, then reports errors, outdated versions, information that nothing updates, and conventions that aren't followed. It also tells me when Updatecli and Dependabot or Renovate update the same files. It only reports, nothing is changed until I ask for it.

That's exactly what I was looking for, the AI agent checks its own work with a deterministic tool.

I ran the audit on the same k3s repository. It found three urgent problems:

- The next scheduled run would downgrade Traefik from 3.8.1 to 3.7.19: someone bumped it by hand, but the pipeline's version filter still targets 3.7.
- `updatecli manifest validate` fails on 7 unknown keys.
- Two pipelines write the same Go image pin, and one of them leaves the Dockerfile behind the other two.

<details><summary>Updatecli audit on github.com/k3s-io/k3s</summary>

```text
Updatecli audit: k3s-io/k3s

Summary

This is a setup of ten hand-written pipelines with no compose file and no published policies. It runs daily across four branches and groups updates into three pull requests. It mostly works, but there are three urgent problems:

- The next run would downgrade Traefik. The pipeline would move it from 3.8.1 back to 3.7.19.
- manifest validate fails on 7 unknown keys.
- Two pipelines write the same Go image pin, and one of them leaves Dockerfile behind the other two.

Counts: 2 errors, 5 warnings, 9 info, plus 6 coverage gaps (all info).

Findings

Severity: error
File:line: updatecli/updatecli.d/traefik.yaml:39
Finding: The pattern: "~3.7" filter would downgrade Traefik. The last commit (c5f6a8ea27) bumped it by hand to 3.8.1, and the dry run now writes 3.7.19 to manifests/traefik.yaml and
  scripts/airgap/image-list.txt. The next scheduled run will open a downgrade pull request on main.
Suggested fix: Change the filter to ~3.8, as the comment in the file says to do when the chart changes. Better still, read the minor version from the current tag in manifests/traefik.yaml
  so nobody has to remember.
────────────────────────────────────────
Severity: error
File:line: golang-alpine.yaml:50, klipper-helm-and-controller.yaml:45,56,63, klipper-lb.yaml:45, local-path-provisioner.yaml:45,52
Finding: manifest validate fails with 7 problems. githubrelease has no branch key, and sources have no disablesourceinput key. Updatecli ignores them at run time, so they have no effect
  and only mislead the reader.
Suggested fix: Delete these keys.
────────────────────────────────────────
Severity: warning (N3)
File:line: golang-alpine.yaml:76-77 and manual.d/k3s-io-kubernetes.yaml:181-184
Finding: Two pipelines write the golang: tag in Dockerfile.test and Dockerfile.manifest, and their pull requests are separate. golang-alpine also reads Dockerfile but never writes it, so
  today's dry run moves those two files to alpine3.25 and leaves Dockerfile on alpine3.24.
Suggested fix: Have golang-alpine write all three Dockerfiles. Ideally, fold the alpine suffix into the k8s/Go pipeline so a single pull request owns the whole golang:X-alpineY tag.
────────────────────────────────────────
Severity: warning (S2)
File:line: every scms.*.spec.token and githubrelease token
Finding: The token is passed through requiredEnv .github.token. Updatecli already reads UPDATECLI_GITHUB_TOKEN and GITHUB_TOKEN from the environment by itself.
Suggested fix: Remove the token: lines and github.token from values.yaml. CI already exports UPDATECLI_GITHUB_TOKEN.
────────────────────────────────────────
Severity: warning
File:line: .github/workflows/updatecli_k8s.yaml:36, updatecli/README.md
Finding: Both use updatecli apply / updatecli diff, which are deprecated aliases.
Suggested fix: Use updatecli pipeline apply and updatecli pipeline diff.
────────────────────────────────────────
Severity: warning
File:line: manual.d/k3s-io-kubernetes.yaml:14-15
Finding: commitmessage.title is deprecated and ignored since v0.114.0. The README already says so.
Suggested fix: Delete it. Commit titles come from the target names.
────────────────────────────────────────
Severity: warning
File:line: both workflows, updatecli-action@…# v3.6.0
Finding: The action is pinned by SHA (good), but it is seven minor releases behind v3.13.0. Dependabot skips it because the config ignores patch updates only, so this may be a separate
  lag.
Suggested fix: Bump to v3.13.0.
────────────────────────────────────────
Severity: info (N3)
File:line: updatek3sroot.yaml:118-134 vs. the other k3s-io pipelines
Finding: The pipelines sharing pipelineid: k3s-io don't have identical scms and actions: k3sroot uses SCM id default, the others use k3s.
Suggested fix: Rename it to k3s and copy the same block.
────────────────────────────────────────
Severity: info
File:line: klipper-helm-and-controller.yaml:15, klipper-lb.yaml:15, local-path-provisioner.yaml:15
Finding: These SCMs are defined but never used. The klipper-lb one also uses .k3s.org instead of .klipper_lb.org.
Suggested fix: Remove them.
────────────────────────────────────────
Severity: info
File:line: get-pwd source in coredns, metrics-server, traefik, local-path-provisioner
Finding: This source is unused: only flannel and klipper-helm have shell targets that need it.
Suggested fix: Remove it from the four files.
────────────────────────────────────────
Severity: info
File:line: coredns, metrics-server, traefik conditions.docker-image
Finding: Each condition checks again that the image tag the source just found in the same image exists.
Suggested fix: Drop them.
────────────────────────────────────────
Severity: info
File:line: manual.d/k3s-io-kubernetes.yaml
Finding: There's no pipelineid, and SCM k3s hard-codes requiredEnv "TARGET_*" where .github.* is used elsewhere. The regex/semver filter has no pattern, which triggers a warning. It also
  needs GITHUB_WORKSPACE to run locally, and the README doesn't mention this.
Suggested fix: Add pipelineid: k8s, use the values keys, add pattern: "*", and document the variable.
────────────────────────────────────────
Severity: info
File:line: manual.d/k3s-io-kubernetes.yaml:16-22, 69-72
Finding: The kubernetes-fork-tag source goes through the kubernetes-fork SCM, so every run clones all of k3s-io/kubernetes just to list its tags. That clone is most of why this run took
  over 10 minutes, and CI pays it once per branch in the matrix.
Suggested fix: Remove the kubernetes-fork SCM and give the source url: "https://github.com/k3s-io/kubernetes.git" and lsremote: true. The gittag schema supports this: it lists tags
  without cloning.
────────────────────────────────────────
Severity: info (N2)
File:line: every name:
Finding: The names don't follow conventional commits.
Suggested fix: Only if you want consistency, e.g. chore(deps): bump traefik.
────────────────────────────────────────
Severity: info (F3/F4, C2)
File:line: no updatecli-compose.yaml
Finding: CI runs updatecli pipeline. There's no validate/test job on pull requests, which is why the validate errors above went unnoticed.
Suggested fix: Add a pull request job running updatecli manifest validate --strict and then pipeline diff. A compose file could come later.
────────────────────────────────────────
Severity: info
File:line: updatek3sroot.yaml:2,116,129
Finding: Trailing whitespace and one-space indentation under sources.
Suggested fix: Cosmetic.

Dependabot doesn't conflict here. Its docker entries never touch ARG GOLANG= (the history shows no such commits), and Updatecli doesn't touch workflows.

Coverage gaps

┌──────────┬──────────────────────────────────────────────────────────────┬───────────────────────────────────────────────────────────┬──────────────────────────────────────────────────┐
│ Severity │                      Version pinned in                       │                 Nothing updates it today                  │                 Suggested cover                  │
├──────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ info     │ Dockerfile:2 ARG XX=tonistiigi/xx:1.6.1                      │ Dependabot doesn't update ARG defaults.                   │ A local dockerimage source + file target,        │
│          │                                                              │                                                           │ pipelineid: other                                │
├──────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ info     │ scripts/airgap/image-list.txt busybox 1.38.0, pause 3.10.2   │ No pipeline covers them.                                  │ A local pipeline modelled on coredns.yaml,       │
│          │ (and their Go/manifest references)                           │                                                           │ addons group                                     │
├──────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ info     │ scripts/version.sh:59-60 VERSION_CNIPLUGINS,                 │ No pipeline covers them.                                  │ githubrelease sources (k3s-io/plugins,           │
│          │ VERSION_FLANNEL_PLUGIN                                       │                                                           │ flannel-io/cni-plugin), k3s-io/other group       │
├──────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ info     │ manifests/traefik.yaml:10,20 chart versions                  │ Only the image is tracked, so chart and image can drift   │ One pipeline that moves the chart and image      │
│          │                                                              │ (the root cause of the Traefik error).                    │ together                                         │
├──────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ info     │ .github/workflows/validate.yaml:65,72 golangci-lint v2.13    │ No pipeline covers it.                                    │ The published golangci-lint/githubaction policy, │
│          │                                                              │                                                           │  or a local pipeline                             │
├──────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│          │                                                              │ Only flannel, helm-controller and k8s are covered. Many   │ No change suggested. /updatecli scan would list  │
│ info     │ go.mod, other modules                                        │ modules are replaced to k3s forks, which is likely        │ what's left                                      │
│          │                                                              │ deliberate.                                               │                                                  │
└──────────┴──────────────────────────────────────────────────────────────┴───────────────────────────────────────────────────────────┴──────────────────────────────────────────────────┘

Pending updates (as of today, main)

- Traefik 3.8.1 → 3.7.19: a downgrade (see the first finding).
- golang 1.26.12-alpine3.24 → alpine3.25 in Dockerfile.test and Dockerfile.manifest only.
- Flannel and helm-controller: their go-mod shell targets were skipped in the local dry run, so whether they have pending updates wasn't checked.
- k8s fork pipeline (manual.d/k3s-io-kubernetes.yaml): every source resolves, the staging-tags condition passes for v1.37.4, and its file targets are already up to date.
- Everything else is up to date.

Not checked

- Release branches: I only ran the dry run for main.
- S4 sign-off: .github/dco.yml exempts members, and the squash-merged bot pull requests pass today, so I didn't report it.

Want me to fix the two errors (the Traefik pattern and the invalid keys), make golang-alpine write all three Dockerfiles, and switch the k8s fork tag lookup to lsremote?
```

</details>

The skill offers more commands than scan, add, and audit. **init** sets up Updatecli in a repository, **hold** stops or limits the updates of a dependency, **policy** writes a new Updatecli policy, **upgrade** replaces deprecated configuration, and **why** explains why a dependency isn't updated.

I plan to improve it in the future, and so far this skill surprised me in a very positive way.

## Try it

Disclaimer: to leverage this skill you'll need to install Git, [jq](https://jqlang.org/), and the latest [Updatecli](https://www.updatecli.io/docs/prologue/installation/) release (at least v0.126.0), and you'll need network access for the dry runs. Depending on your project you may also
need to set some read-only tokens, like `UPDATECLI_GITHUB_TOKEN` for GitHub.

To install the skill (this needs Node.js 22.20 or later):

```sh
npx skills add updatecli/skills
```

It asks you which AI agents should get the skill. If you use Claude Code, you can also install it as a plugin, so you also get the updates:

```
/plugin marketplace add updatecli/skills
/plugin install updatecli@updatecli
```

Then you can run the following commands:

| Command | What it does |
| --- | --- |
| `/updatecli init` | Sets up Updatecli in a repository |
| `/updatecli scan` | Looks for every potentially outdated piece of information |
| `/updatecli add <id>` | Covers an item from the scan list |
| `/updatecli audit` | Reviews your Updatecli manifests |

If you installed the Claude Code plugin, commands are prefixed with the plugin name, so `/updatecli scan` becomes `/updatecli:updatecli scan`.
And if your AI agent doesn't support slash commands, just ask in plain words, like "what else in this repository could go stale?" or "audit my Updatecli configuration".

The agent writes Updatecli configuration and the scan list in your repository, and checks them with Updatecli in dry run mode. It never runs `updatecli apply` unless you ask for it, so it doesn't push commits or open pull requests on its own. That's also why a read-only token is enough.

Feel free to try it and share your feedback on [this GitHub discussion](https://github.com/orgs/updatecli/discussions/11556).
