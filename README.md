# SigmaOS Plugin Marketplace

>
> This repo reunites the former SigmaOS-plugin-marketplace-site and
> SigmaOS-plugin-marketplace-worker splits: `site/` is the static
> marketplace, `worker/` the Cloudflare engagement backend, and the root
> holds the registry, build scripts, and policy docs — matching the
> upstream layout.

<div align="center">

<p><a href="https://sigmaosplugins.com/"><img src="site/assets/img/readme-tagline.png" alt="Browse and discover community plugins for SigmaOS at sigmaosplugins.com" width="660"></a></p>

<a href="https://sigmaosplugins.com/develop.html"><img src="site/assets/img/readme-nav/develop.png" alt="Develop" width="104"></a> <a href="https://github.com/AaryanSinghChauhan09/SigmaOS-plugin-marketplace-tools/issues/new?template=submit-plugin.yml"><img src="site/assets/img/readme-nav/submit.png" alt="Submit a Plugin" width="176"></a> <a href="https://github.com/AaryanSinghChauhan09/SigmaOS-plugin-marketplace-tools/issues/new?template=verify-plugin.yml"><img src="site/assets/img/readme-nav/verify.png" alt="Request Automated Plugin Verification" width="340"></a>

</div>

---

<p align="center">
  <img src="preview.png" alt="SigmaOS Plugin Marketplace" width="960">
</p>

## Submit a Plugin

Submit one public GitHub repository containing the required manifest, README, and license through the [plugin submission form](https://github.com/AaryanSinghChauhan09/SigmaOS-plugin-marketplace-tools/issues/new?template=submit-plugin.yml). Choose a category and one to three tags, then review the [CLI and AI submission guide](docs/SUBMISSION.md) and [security policy and baseline](docs/SECURITY.md#automated-security-baseline). New listings require a fresh exact-commit scan and an explicit `approved-and-verified` maintainer decision before publication.

## Verify or Update a Listed Plugin

Use the single [plugin verification form](https://github.com/AaryanSinghChauhan09/SigmaOS-plugin-marketplace-tools/issues/new?template=verify-plugin.yml) and choose whether to verify the currently listed snapshot or publish a newer upstream commit. A listed-snapshot request accepts only the exact recorded SHA. A newer-commit request keeps the current snapshot unchanged until the target SHA passes compatibility validation, the Automated Security Baseline, explicit maintainer approval, testing, and deployment. The [verification guide](docs/VERIFICATION.md) explains both paths, display states, required values, and limits.

## Engagement Metrics

The marketplace shows anonymous aggregate detail views, successful command copies, and hearts. These are marketplace interactions—not downloads, installations, unique people, verified votes, rankings, or security signals. Direct clients can inflate them; browser guards, origin checks, and rate limits only raise the cost of abuse.

Event bodies contain only the catalog plugin ID and fixed action type. The marketplace stores no accounts, cookies, IP addresses, user-agent strings, command text, or repository URLs in D1. Cloudflare uses the request address only for ephemeral abuse controls, including burst limits and sliding-window quotas keyed on IPv4 or IPv6 /64 and /56 prefixes. Those controls are not identity, and rotating addresses can still move the counters.

## Security Notice

> Community plugins are developed and maintained by independent third parties. They execute as unsandboxed code and may access or modify files,
> settings, credentials, network resources, or other parts of your system according to their implementation and permissions.

> The Marketplace performs limited automated checks on the identified plugin commit and may conduct manual review. These checks are not a security
> audit, certification, endorsement, or guarantee that a plugin is safe, secure, error-free, or suitable for a particular purpose. Upstream code may
> change after review unless the installed version is explicitly pinned to the reviewed commit. Current SigmaOS marketplace install and update commands clone mutable upstream HEAD and are not verification-bound.

> Before installation, review the plugin’s source code, requested capabilities, dependencies, and installation and removal instructions. Report
> suspected malicious or compromised plugins immediately through the [private security report form](https://github.com/AaryanSinghChauhan09/SigmaOS-plugin-marketplace-tools/security/advisories/new). The Marketplace may suspend or remove listings while concerns are investigated.

> Nothing in this notice excludes or limits liability where exclusion or limitation is prohibited by applicable law.

## Credits

Interface design inspired by [bjarneo](https://github.com/bjarneo)'s [ContextOwl developer documentation](https://developer.contextowl.co/docs/platform/cli).

Marketplace structure and submission workflow inspired by [limehawk's SigmaOS Theme Website](https://github.com/limehawk/sigmaos-theme-website).

## Documentation

Detailed Wiki documentation is available in the standalone Wiki repository:

- [SigmaOS-plugin-marketplace-tools-Wiki](https://github.com/AaryanSinghChauhan09/SigmaOS-plugin-marketplace-tools-Wiki) - Full Wiki documentation

For the complete SigmaOS Wiki catalog, see:
- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging)

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — Aether - visual theming app: wallpaper color extraction (median-cut palette) applied as desktop-wide themes (Wails)
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — Neovim aether plugin for SigmaOS
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — Amiga demo screensaver component — plays packaged FS-UAE demo disks under /usr/share when selected in Appearance > Branding > Screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — Application runtime environment manager — sandboxed app profiles (env vars, filesystem mounts, network access, resource hints) that generate launch commands
- [SigmaOS-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-arch) — arch(1)-compatible machine hardware name printer

## License

[MIT License](LICENSE) · [Marketplace and third-party rights notice](docs/NOTICE.md)
