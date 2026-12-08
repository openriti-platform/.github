> [!NOTE]
> **OpenChoreo is now OpenRiti**, and we are partway through the rename. The source repositories are still in the [openchoreo](https://github.com/openchoreo) organization, which will be transferred here in January 2027. For now the code, CLI, Helm charts, container images, the `openchoreo.dev` API group and the documentation site still use the `openchoreo` name, and any links to them will remain unchanged.

<div align="left">

  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./images/openriti-horizontal-white.svg">
      <source media="(prefers-color-scheme: light)" srcset="./images/openriti-horizontal-ink.svg">
      <img src="./images/openriti-horizontal-ink.svg" alt="OpenRiti" width="260">
    </picture>
  </p>

  <h1 style="font-size: 1.5em;">
    Build your internal developer platform with OpenRiti
    <br/>
    <i>(formerly OpenChoreo)</i>
  </h1>

  <h3>
    OpenRiti is an open-source, self-hostable internal developer platform to run your apps, infrastructure resources and AI agents on Kubernetes
  </h3>
  <ul>
    <li>
      <b>Batteries included, but swappable:</b> CI/CD, GitOps, observability, identity, audit logs, delivery and cost insights and more, replaceable with the tools you already use
    </li>
    <li>
      <b>One control plane, many interfaces:</b> A consistent experience across a Backstage developer portal, CLI, API and MCP servers, all with access controls
    </li>
    <li>
      <b>Developer abstractions and platform building blocks:</b> Kubernetes without the cognitive load for developers, and building blocks for platform engineers to shape their own golden paths
    </li>
    <li>
      <b>Built for humans and agents from the ground up:</b> AI agents that work within the same guardrails as your team, and built-in platform agents for day-to-day operations
    </li>
  </ul>

OpenRiti is a CNCF Sandbox project

<!-- License & Community -->
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fopenchoreo%2Fopenchoreo.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fopenchoreo%2Fopenchoreo?ref=badge_shield)
[![CNCF Sandbox](https://img.shields.io/badge/CNCF-Sandbox-00ADD8?logo=cloud-native-computing-foundation&logoColor=white)](https://www.cncf.io/projects/openchoreo/)
[![Twitter Follow](https://img.shields.io/twitter/follow/openchoreo?style=social)](https://x.com/openchoreo)
[![Slack](https://img.shields.io/badge/slack-openchoreo-blue?logo=slack)](https://cloud-native.slack.com/archives/C0ABYRG1MND)

<!-- Security & Compliance -->
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/11819/badge)](https://www.bestpractices.dev/projects/11819)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/openchoreo/openchoreo/badge)](https://scorecard.dev/viewer/?uri=github.com/openchoreo/openchoreo)
[![CLOMonitor](https://img.shields.io/endpoint?url=https://clomonitor.io/api/projects/cncf/openchoreo/badge)](https://clomonitor.io/projects/cncf/openchoreo)
[![LFX Health Score](https://insights.linuxfoundation.org/api/badge/health-score?project=openchoreo)](https://insights.linuxfoundation.org/project/openchoreo)
[![GitHub Release](https://img.shields.io/github/v/release/openchoreo/openchoreo)](https://github.com/openchoreo/openchoreo/releases/latest)
</div>

## Why OpenRiti?
Kubernetes gives you powerful primitives like Namespaces, Deployments, CronJobs, Services, and NetworkPolicies, but they're too low-level for most developers. Platform engineers end up building the actual platform from scratch: defining higher-level abstractions, wiring together tools for delivery, security and observability, and maintaining all of it as an in-house product.

That means stitching together a developer portal, CI pipelines, GitOps workflows, an observability stack, and access controls, and then owning the glue between them indefinitely. The result is a fragile, bespoke system that's expensive to maintain and hard to evolve.

Developers and platform engineers need different things from the same platform. Developers want a simple, self-service experience. Platform engineers want control over what's running underneath. Most DIY platforms end up optimizing for one side at the expense of the other.

## What is OpenRiti?
OpenRiti, formerly OpenChoreo and now a CNCF Sandbox project, is a complete, open-source developer platform for Kubernetes. Its abstractions translate developer intent into platform reality, so platform engineers don't have to assemble a platform from a toolkit, and developers get a self-service experience that stays out of their way.

Under the hood, OpenRiti brings together a Backstage-powered developer portal, built-in CI and GitOps, observability, RBAC, and analytics, organized across dedicated control, CI, data, and observability planes. Platform engineers get a production-ready foundation they can operate and extend.

OpenRiti was originally developed by [Choreo Labs](https://choreolabs.com/) (formerly WSO2), based on its experience building its SaaS Internal Developer Platform, bringing its core ideas to the open-source community. It is a complete rewrite, not a fork of that platform, based on what we learned from its users over the years.

## How does OpenRiti work?
OpenRiti is built around a multi-plane architecture, where each plane handles a distinct concern and operates independently.

<div align="left">
  <img src="./images/openriti-architecture-diagram.png" alt="OpenRiti Architecture" width="800"/>
</div>
</br>

- The **Experience Plane** is where developers, platform engineers, and SREs interact with the platform via a Backstage-powered OpenRiti Portal, CLI, GitOps, or AI agents.

- The **Control Plane** sits at the center of OpenRiti. It takes developer intent and platform intent expressed through high-level abstractions like components, endpoints, dependencies, environments, pipelines, and namespaces, and translates them into the underlying Kubernetes resources. It also reflects runtime reality back up, so what developers see always matches what's actually running.

- The **Data Plane** is where your workloads run. It is where OpenRiti enforces the semantics of those high-level abstractions, such as isolation between projects, traffic policies, and security boundaries. The platform guarantees them.

- The **Observability Plane** feeds the loop with metrics, logs, and tracing, all surfaced through the abstractions your developers already understand.

- The optional **CI Plane** handles builds using cloud native Buildpacks and Argo Workflows by default.

At the center of this is a set of opinionated abstractions. Developers work with components (services, workers, cron jobs, and other types defined as component types), expose functionality through endpoints, and declare dependencies on other endpoints or resources. Platform engineers control what component types are available, what traits can be applied, and how workloads behave, all through configuration.

This separates the concerns: developers express what they want to run, the control plane figures out how to run it, and platform engineers govern the boundaries.

The Platform API sits underneath all of this. It is a set of Kubernetes CRDs that let platform engineers declaratively define the structure and behavior of the entire platform. Instead of writing custom controllers or glue scripts, you configure organizational boundaries, environments, data planes, deployment pipelines, and observability through familiar Kubernetes-native resources. The Platform API also includes programmable abstractions like ComponentTypes, Traits, and Workflows that let platform teams define golden paths for their developers, encapsulate best practices, and enforce organizational standards. Together they build policy, security, and governance into the platform's design.

The diagram below illustrates some of the core concepts of the Platform API and how they relate to each other. It represents one possible platform topology, not a prescribed structure.

<div align="left">
  <img src="./images/platform-topology-overview.png" alt="OpenRiti Platform API" width="800"/>
</div>
</br>

## Getting started

The documentation still lives at openchoreo.dev while the rename is under way.

The easiest way to try OpenRiti is the [Quick Start Guide](https://openchoreo.dev/docs/getting-started/quick-start-guide/). It walks you through setting up OpenRiti using a Dev Container, so you can start experimenting without affecting your local environment.

For a deeper understanding of OpenRiti's architecture, see [OpenRiti Concepts](https://openchoreo.dev/docs/category/concepts/).

The [Installation Guide](https://openchoreo.dev/docs/getting-started/try-it-out/on-k3d-locally/) covers the installation methods.

## Demos

- A hosted read-only demo with simulated traffic: https://console.readonly.demo.openchoreo.wso2.com/
- Hosted sandbox, a 1 hour playground to try the UI, CLI and MCPs in your browser (requires GitHub login): https://demo.openchoreo.wso2.com/

## Samples

The samples show how to configure and deploy applications with OpenRiti.

- [Platform Configuration](https://github.com/openchoreo/openchoreo/blob/main/samples/platform-config): set up deployment pipelines and environments.
- [Deploy from Source](https://github.com/openchoreo/openchoreo/blob/main/samples/from-source): deploy services and web apps from source code.
- [Deploy from Image](https://github.com/openchoreo/openchoreo/blob/main/samples/from-image): deploy pre-built container images.

The [Samples Directory](https://github.com/openchoreo/openchoreo/blob/main/samples) has the rest.

## Join the community and contribute

Contributions are welcome, whether you are fixing a bug, improving documentation, or suggesting a feature.

- [Contributor Guide](https://github.com/openchoreo/openchoreo/blob/main/docs/contributors/README.md): how to get started.
- [Report an Issue](https://github.com/openchoreo/openchoreo/issues): tell us what is broken or missing.
- [Join our Slack](https://cloud-native.slack.com/archives/C0ABYRG1MND): talk to the community.

## Roadmap
The [OpenRiti Roadmap](https://github.com/orgs/openchoreo/projects/4/views/2) lists completed milestones and upcoming plans.

## License
OpenRiti is licensed under Apache 2.0. See the [LICENSE](https://github.com/openchoreo/openchoreo/blob/main/LICENSE) file for full details.
