# Claude skills for WordPress and WooCommerce

Six [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that teach Claude how experienced WordPress developers work. Install them once and Claude Code (or any Claude app that supports skills) uses the right one automatically when the task fits.

They come from 8 years and more than 400 WordPress and WooCommerce projects: the mistakes that keep showing up in client code, plugin reviews and slow sites, written down as checklists Claude can follow.

| Skill | Claude uses it when you ask it to... |
|---|---|
| [wp-plugin-security-review](skills/wp-plugin-security-review/SKILL.md) | audit a plugin or theme for security holes: access control, nonces, SQL injection, XSS, file uploads, SSRF. Reports findings by severity with the fix. |
| [wp-coding-standards](skills/wp-coding-standards/SKILL.md) | write or clean up WordPress code the way core and WordPress.org reviewers expect: prefixes, sanitizing and escaping, i18n, assets, phpcs. |
| [woocommerce-extension-dev](skills/woocommerce-extension-dev/SKILL.md) | build WooCommerce features that work today: HPOS orders, the block Cart and Checkout, product and order CRUD, cart prices and fees, B2B rules, emails. |
| [wp-performance-audit](skills/wp-performance-audit/SKILL.md) | find why a site is slow: autoloaded options, slow queries, external calls, cron, LCP images, render-blocking assets, page builder bloat, caching. |
| [elementor-widget-dev](skills/elementor-widget-dev/SKILL.md) | create custom Elementor widgets with proper controls, responsive styles, typography, dynamic tags and safe rendering. |
| [wp-plugin-release](skills/wp-plugin-release/SKILL.md) | ship a plugin version: version bump, readme.txt, Plugin Check, a clean zip, WordPress.org submission and SVN tags. |

## Install

### Claude Code, for all your projects

```bash
git clone https://github.com/tanveerjafri/claude-skills-wordpress.git
mkdir -p ~/.claude/skills
cp -r claude-skills-wordpress/skills/* ~/.claude/skills/
```

### Claude Code, for one project

Copy the skills you want into the project's `.claude/skills/` folder and commit them, so everyone on the project gets them:

```bash
mkdir -p .claude/skills
cp -r /path/to/claude-skills-wordpress/skills/woocommerce-extension-dev .claude/skills/
```

### Claude apps

In a Claude app that supports custom skills, zip one skill folder (for example `wp-plugin-security-review`) and upload it in the app's skills settings.

## Try it

After installing, ask Claude Code things like:

- "Review this plugin for security issues before I submit it to WordPress.org."
- "Add a wholesale price for the B2B customer role that also works on the block checkout."
- "Why is this WooCommerce store slow? Start with the database."
- "Build an Elementor widget for this pricing table design."
- "Get version 1.3.0 of this plugin ready for release."

You don't need to name the skill. Claude reads each skill's description and loads the one that fits.

## How a skill works

Each skill is a folder with a `SKILL.md` file. The top of the file has a `name` and a `description`, which say when to use it; the rest is the checklist Claude follows. Edit them to match how your team works, or add your own in the same format.

## Contributing

Found a rule that is out of date, or a mistake Claude still makes? Open an issue or a pull request with the case and the fix.

## License

MIT. See [LICENSE](LICENSE).

## Author

Written by [Tanveer Jafri](https://tanveerjafri.com), WordPress and WooCommerce developer and plugin author. Need a hand with a WordPress project? [Get in touch](https://tanveerjafri.com/contact/).
