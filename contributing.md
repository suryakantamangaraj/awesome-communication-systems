# Contribution Guidelines

> **Before opening a pull request**, search the existing list to make sure your suggestion is not already included.
> Pull requests titled `Update README.md` will be closed without review — please use a descriptive title.

Thank you for helping make this the most useful wireless and cellular communication systems resource list. Every quality addition matters. 🙌

---

## What Belongs Here

This list targets **wireless engineers, researchers, and students**. A resource is a good fit if it:

- Is directly relevant to **wireless or cellular communication** — 5G, 4G/LTE, 3G/UMTS, 2G/GSM, SATCOM, SDR, spectrum analysis, or wireless simulation.
- Is **actively maintained** (significant activity in the last 12 months, or a stable long-term-support release).
- Is **openly accessible** — free to read, download, or use without a paywall where possible.
- **Stands out** in some meaningful way: adoption, documentation quality, academic recognition, or unique capability.

---

## What Does NOT Belong Here

Please do not submit resources that:

- Are unrelated to wireless or cellular communication (e.g., general networking, REST APIs, messaging queues).
- Return a 404 or are otherwise unreachable.
- Use plain `http://` — all links must use `https://`.
- Duplicate something already on the list.
- Have been unmaintained for 2+ years with no active fork.

---

## Pull Request Checklist

Before submitting, confirm **all** of the following:

- [ ] I searched the list and confirmed this is not a duplicate.
- [ ] The link opens correctly in a browser and uses `https://`.
- [ ] The resource is directly related to wireless or cellular communication systems.
- [ ] The resource has been active or maintained within the last 12 months.
- [ ] I am submitting **one resource per pull request**.
- [ ] My entry follows the format below exactly.
- [ ] My description starts with a capital letter and ends with a period.
- [ ] My PR title is descriptive (e.g. `Add srsRAN Project to 5G and Beyond`).

---

## Entry Format

Follow the [sindresorhus/awesome](https://github.com/sindresorhus/awesome/blob/main/awesome.md) standard exactly:

```markdown
- [Resource Name](https://link-to-resource) - One sentence description starting with a capital letter, ending with a period.
```

**Rules:**

- Description is **mandatory** — entries without a description will be rejected.
- Description must start with a capital letter and end with a period.
- Keep descriptions to a single, informative sentence (aim for under 120 characters).
- Place your addition at the **bottom** of the most relevant section.
- If no existing section fits, propose a new one with a clear heading.

**Example:**

```markdown
- [srsRAN Project](https://github.com/srsran/srsRAN_Project) - Open-source, standards-compliant 5G RAN software stack from Software Radio Systems.
```

---

## Sections at a Glance

| Section | What goes here |
|---|---|
| **5G and Beyond** | 5G NR specs, open-source cores, Open RAN tools |
| **4G and LTE** | LTE specifications, eNB/UE stacks, EPC implementations |
| **3G and UMTS** | UMTS/WCDMA standards, HSPA resources, network stacks |
| **2G and GSM** | GSM standards, open-source BTS, protocol analysers |
| **Satellite Communications** | LEO/MEO/GEO tools, TLE trackers, ground station software |
| **Software-Defined Radio** | SDR hardware, frameworks, receivers, and signal tools |
| **Simulators and Testbeds** | NS-3 modules, MATLAB toolboxes, real-world testbeds |
| **Spectrum and Signal Analysis** | RF monitoring, spectrum visualisers, signal decoders |
| **Books** | Textbooks on wireless, cellular, and satellite systems |
| **Courses** | Free university courses or MOOCs on wireless topics |
| **Research Papers** | Foundational or influential peer-reviewed papers |
| **Communities** | Forums, mailing lists, and community channels |

---

## Questions?

Open an [issue](https://github.com/suryakantamangaraj/awesome-communication-systems/issues) and tag it `question`. We are happy to help you find the right section for your contribution.
