# SHAPER OS V1.15 — shape what comes next, with AI agents

Current scoped direction: [25 October composition, ownership and continuity](decisions/2026-10-25-COMPOSITION-OWNERSHIP-AND-CONTINUITY.md).
Task navigation and source custody: [source roles](docs/architecture/SOURCE-ROLES.md);
scale relationships: [composition](docs/architecture/COMPOSITION.md).
These pages join the finite foundation; existing adopted revisions remain explicit.

**This is organized thought for AI agents: an ideal scene, intentions, laws
and logical recipes to materialize in an orderly way. It is not a `.deb`, an
executable or a code distribution.** Human guides explain the same material at
several depths. Increasingly capable agents can produce better realizations
without making today's code the limit of tomorrow's design.
See the [recipe direction](decisions/2026-10-07-INTENTIONAL-RECIPES.md).


SHAPER OS gives humans and AI agents a shared framework for turning intentions
into systems that fit real needs. It connects purpose, responsibilities,
relationships, action and learning, while leaving room to improvise, explore
and discover possibilities that have not yet been imagined.

The human remains in command. Agents expand the ability to think, build and
explore. Different perspectives reveal new possibilities and help improve the
work. The framework grows through that practical experience.

## Shared working method

**Understand together. Give form. Put it to use. Learn.**

1. **Understand:** start with the human's idea and a concrete example. Share
   enough context to explain the desired result in simple words.
2. **Shape:** agree on the intention, essential rules and what success looks
   like. Leave room for the agent to choose suitable means.
3. **Realize:** build or adapt within the mandate, then check the actual result
   and its usefulness with the human.
4. **Learn:** compare expectations with experience, challenge each other's
   interpretation and improve the recipe. Seek another perspective when useful.

**Elaboration makes an idea transferable. Realization gives it a useful form.**
The human keeps direction; the agent contributes initiative and counter-review.
Neither agreement nor confidence removes every blind spot. Constructive integrity
means preserving the intention, reporting reality honestly and making useful
corrections.

Use this method at the scale needed: a simple change needs a simple explanation.
Each project keeps its own intent and rules and links here rather than copying
another manifesto. This guide explains how to work; it grants no new authority.
See the [recipe direction](decisions/2026-10-07-INTENTIONAL-RECIPES.md) for detail.

## The human pilots from a map

The starting point is the human's map of needs, actors, relationships and desired
outcomes. A capable, well-educated agent helps clarify that map and turns it into
ordered recipes and realizations. The tandem learns from the result and improves
the map. No special mapping tool or pre-existing SHAPER executable is required.

## Discover the ideal scene

An entity has a logical **space** (technical term: universe): the sum of the
services suited to its activity. **Helm** lets the human pilot that scope within
their jurisdiction. Governors coordinate creation work, which reaches them
through a guichet, and makers — the fabrication workshop — carry it out.
Components (functional units) provide the capabilities of each service, with
clear responsibilities and relationships.

This pattern can recur at different scales: that is its **fractal** expression.
Common principles support a diversity of compositions, activities and ways of
working.

Read [the ideal scene and first exercise](docs/IDEAL-SCENE.md), then try the
method with an agent on a situation that matters to you.

## Choose your entrance

To begin building, give a capable agent this repository and a simple request:

> Create a SHAPER OS universe called univ-example locally using Podman.

**The agent writes the implementation from the documented intentions and
contracts.** This repository is self-contained and deliberately code-free: its
[LAW](LAW.md), [RULES](RULES.md), boot and unit contracts are all present here.
You need neither another SHAPER OS edition nor an existing implementation.
Read the [local operational corpus](docs/GOVERNING-CORPUS.md#mandatory-local-operational-corpus).
The [rulebook](RULES.md#complete-rulebook) has seven shorter canonical parts
to support complete reading through bounded agent tools; all parts remain required.
See the
[starting requests and prerequisites](docs/examples/CREATE-A-UNIVERSE.md).

- Human readers: [five reading depths](docs/human/READING-GUIDE.md).
- AI agents: [agent entrance](AGENTS.md) and [ordered reading board](docs/CONTEXT-INDEX.md).
- Purpose and evolution: [intent](INTENT.md).
- Words and relationships: [glossary](docs/GLOSSARY.md) and
  [component, package and functional unit](docs/architecture/VOCABULARY-BOUNDARY.md).
- Learning through practice: [self-checks](docs/human/METACOGNITION.md),
  [comprehension exercises](docs/examples/COMPREHENSION-CHECKS.md) and
  [worked answers](docs/examples/WORKED-ANSWERS.md).
- Building the common base of each service (the reference stem cell):
  [construction procedure](docs/procedures/01-REFERENCE-UNIVERSE.md)
  and [current realization profile](docs/profiles/SEPTEMBER-CONTAINER-MARIADB.md).
- Asking an agent to create a universe on your machine:
  [a concrete starting request](docs/examples/CREATE-A-UNIVERSE.md), locally or
  over SSH, with Podman or LXC hosting.

## An enduring framework, evolving realizations

This repository carries the framework in English: intentions, principles,
contracts, explanations and examples. The agent creates concrete code, tests
and deployment material in a separate realization workspace. Existing code can
be reused when appropriate; it is optional. As agents and tools improve, new
realizations can preserve what matters while improving how it is achieved.

After services or their components have been built and verified, a registry is
recommended for reproducible reuse and duplication. It can come later; see the
[first-construction direction](decisions/2026-10-05-FIRST-CONSTRUCTION-AND-REUSE.md).

Versioned source ownership makes continued improvement explicit. The
[governing corpus](docs/GOVERNING-CORPUS.md),
[reading contract](docs/READING-CONTRACT.md),
[source map](review/SOURCE-MAP.md) and
[editorial ledger](review/READING-LEDGER.md) make its evolution traceable.
The [practical-use direction](decisions/2026-10-02-PRACTICAL-USE-AND-REFERENCE-SCENE.md)
records this presentation and daily use.

## Shared meaning and private discussions

Public sources carry reusable intentions, laws and explanatory meaning. The
human–AI working discussions and original conception conversations remain
private, under separate custody. They are not a public dataset or a prerequisite
for using this corpus. Source attribution identifies adopted reusable direction
without reproducing private dialogue or linking private archives.

## Explore the ecosystem

- [SHAPER Three Layers](https://github.com/xavdp-pro/shaper-three-layers): OS,
  Runtime and Workspace.
- [PodMesh](https://github.com/xavdp-pro/podmesh): container management for concrete
  realizations.
- [RARMURE](https://github.com/xavdp-pro/RARMURE): Real-Time Fractal Vibe Coding,
  an independently owned exploration of parallel software construction.
- [Public site](https://xavdp.pro/en/shaper-os): SHAPER OS and its intended experience.

RARMURE owns its own intentions, variants and realization records. Its source
relationship supplies context without changing this framework's adopted scope.

## Dedication

[Personal dedication by Xavier de Poorter](DEDICATION.md).

## Work with Xavier de Poorter

I design and build infrastructure, custom applications and SaaS products. If you’re starting a project or need help with an existing system, email me directly at [xavier@xavdp.pro](mailto:xavier@xavdp.pro). A few lines about what you want to build or improve are enough. [Explore my work](https://xavdp.pro/).

---

## Support

If you find this project useful and would like to support its development, you can buy me a coffee:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/xavdp)
