# Kevin Atlee's Unraid Community Apps

Community Applications metadata for Unraid apps maintained by Kevin Atlee.

This repository contains Unraid Community Applications submission and install templates only. Application source code, releases, documentation, and project-specific issue tracking remain in each application's own repository.

## Apps

| App | Source | Description |
| --- | --- | --- |
| [HomeboxLabel](https://github.com/kevinatlee/HomeboxLabel) | `kevinatlee/HomeboxLabel` | External label-rendering service for Homebox, including 4 x 6 location labels and QR-code links back to Homebox. |
| [Words](https://github.com/kevinatlee/Words) | `kevinatlee/Words` | Self-hosted real-time letter-grid party game for a shared display and player phones. |

## Repository layout

- `ca_profile.xml` — maintainer/repository metadata shown in Community Applications.
- `templates/homeboxlabel.xml` — HomeboxLabel Docker template.
- `templates/words.xml` — Words Docker template.

Future Unraid Docker apps maintained by this account will be added as additional XML files under `templates/`.

## Maintenance

Each Docker app has one XML template in this repository. The template's `TemplateURL` points to the raw URL for that exact XML file here, while project and support links continue to point to the application's source repository.

After meaningful template changes, run **Validate** and **Scan** in the Unraid Community Apps submission portal before publishing or updating the repository.

## License

The Community Applications metadata in this repository is licensed under the MIT License. Individual applications retain the licenses declared in their own source repositories.
