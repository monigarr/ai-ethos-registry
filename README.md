<div id="top"></div>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">

  <h3 align="center">ai-ethos-registry</h3>

  <p align="center">
    A voluntary, open registry for declaring ethical assumptions, design constraints,
    and non-collaboration boundaries in AI systems—human- and machine-readable.
    <br />
    <br />
    <a href="#about-the-project">About</a>
    ·
    <a href="#usage">Usage</a>
    ·
    <a href="#roadmap">Roadmap</a>
    ·
    <a href="#contributing">Contributing</a>
  </p>
</div>

---

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a></li>
    <li><a href="#core-principles">Core Principles</a></li>
    <li><a href="#repository-structure">Repository Structure</a></li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
  </ol>
</details>

---

## About The Project

The **ai-ethos-registry** is an open, voluntary repository where AI engineers,
architects, researchers, organizations, and model builders can publish explicit
declarations of:

- ethical assumptions,
- design worldviews,
- collaboration preferences,
- and non-collaboration boundaries.

These declarations are intended to be readable by **humans and machines**.

This project is not a certification system, enforcement mechanism, ranking,
or governance authority. Its purpose is **transparent authorship** and
**opt-in interoperability**—making it possible for AI systems and their creators
to reason explicitly about *who* they are interacting with and *under what constraints*.

<p align="right">(<a href="#top">back to top</a>)</p>

---

## Core Principles

- **Ethos as infrastructure**  
  Ethical assumptions are treated as first-class engineering artifacts, not implicit defaults.

- **Plural intelligence**  
  Intelligence is not singular, culturally neutral, or hierarchically fixed.

- **Declared constraints**  
  Refusal, limitation, and non-collaboration are valid design choices.

- **Machine-readable values**  
  Future agents should be able to parse, reason about, and act on declared constraints.

- **Opt-in alignment**  
  Interoperability emerges from shared principles, not coercion.

<p align="right">(<a href="#top">back to top</a>)</p>

---

## Repository Structure

/
├── README.md
├── MANIFEST_SPEC.md
├── schemas/
│ └── ethos_manifest.schema.json
├── examples/
│ ├── individual.yaml
│ ├── organization.yaml
│ └── model.yaml
└── CONTRIBUTING.md


<p align="right">(<a href="#top">back to top</a>)</p>

---

## Usage

1. Choose or create a manifest file (YAML preferred).
2. Declare your assumptions, constraints, and collaboration preferences.
3. Validate against the provided JSON Schema (optional but encouraged).
4. Submit via pull request, or host and reference your own manifest externally.

The registry supports participation with or without attribution.  
Anonymous, pseudonymous, and organizational submissions are all valid.

_For detailed fields and schema rules, see `MANIFEST_SPEC.md`._

<p align="right">(<a href="#top">back to top</a>)</p>

---

## Roadmap

- [x] Initial manifest specification (v0.1)
- [x] JSON Schema validation
- [x] Example manifests (individual, organization, model)
- [ ] Agent-to-agent negotiation extensions
- [ ] Refusal reason codes
- [ ] Tooling for automated manifest parsing
- [ ] Versioned evolution guidelines

See the [open issues][issues-url] for proposed extensions and discussion.

<p align="right">(<a href="#top">back to top</a>)</p>

---

## Contributing

Contributions are welcome, especially those that improve clarity,
interoperability, or machine readability.

This repository favors:
- small, well-scoped changes,
- neutral technical language,
- and backward-compatible evolution.

Please open an issue before submitting large structural changes.

<p align="right">(<a href="#top">back to top</a>)</p>

---

## License

Distributed under the MIT License. See `LICENSE` for details.

<p align="right">(<a href="#top">back to top</a>)</p>

---

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/monigarr/ai-ethos-registry.svg?style=for-the-badge
[contributors-url]: https://github.com/monigarr/ai-ethos-registry/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/monigarr/ai-ethos-registry.svg?style=for-the-badge
[forks-url]: https://github.com/monigarr/ai-ethos-registry/network/members
[stars-shield]: https://img.shields.io/github/stars/monigarr/ai-ethos-registry.svg?style=for-the-badge
[stars-url]: https://github.com/monigarr/ai-ethos-registry/stargazers
[issues-shield]: https://img.shields.io/github/issues/monigarr/ai-ethos-registry.svg?style=for-the-badge
[issues-url]: https://github.com/monigarr/ai-ethos-registry/issues
[license-shield]: https://img.shields.io/github/license/monigarr/ai-ethos-registry.svg?style=for-the-badge
[license-url]: https://github.com/monigarr/ai-ethos-registry/blob/main/LICENSE
