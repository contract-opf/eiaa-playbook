# EIAA Playbook

A contract-review **playbook** for **Educational Affiliation Agreements for
Student Internships (EIAA)** — the agreements Exos enters into with educational
institutions whose students train at Exos sites.

It codifies Exos's standard positions: for each topic, the standard-form
language, the variations that are acceptable without a redline, and the changes
that must be pushed back on. It is expressed in the
[Open Playbook Format (OPF)](https://github.com/contract-opf/opf) and is executed
by [`contract-opf/contract-toaster`](https://github.com/contract-opf/contract-toaster).

> **Not legal advice.** This playbook encodes one organization's negotiating
> positions for reference. Any review it drives is a tool recommendation only —
> attorney approval required.

## What's here

```
eiaa-playbook/
├── playbook/
│   ├── eiaa-v1.0.0.json            # the playbook: topics, positions, acceptable variations, rules
│   └── eiaa-v1.0.0.sections.json   # section structure incl. §10 sub-clause splits
├── standard-forms/
│   ├── eiaa-v1.0.0.SYNTHETIC.docx  # synthetic placeholder standard form (see note)
│   ├── eiaa-v1.0.0.anchor-map.json # versioned, hashed anchor map
│   └── README.md
└── docs/
    └── playbook-governance.md      # how versions are reviewed, approved, and activated
```

## The standard form is synthetic

`eiaa-v1.0.0.SYNTHETIC.docx` is a **synthetic placeholder** — short, de-branded
prose that reproduces the required section *structure* (every anchor, including
the §10 sub-clause splits) so the loader / anchor-map / diff code paths work
offline. It is **not** the real standard-form text. See
[`standard-forms/README.md`](standard-forms/README.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).
