# syncfusion-license-doctor

Skill for diagnosing Syncfusion licensing problems in any project. It runs the app to capture the
real banner, popup or watermark text, validates the key with Syncfusion's own validator, and reports
whether the cause is the key or the way the key is registered. When the key is valid, it fixes
registration mistakes. It never prints, stores or commits a license key.

## Quick Start

### Using npx

The following command installs the skill into your workspace.

```bash
npx skills add https://gitea.syncfusion.com/essential-studio/license-doctor-skill.git
```

Then describe the problem to your agent in plain words:

```text
My Syncfusion PDF Viewer shows a license banner even though I registered the key.
```

## Requirements

- Node.js 18 or later, to run the scanner
- The .NET 8 SDK, to validate keys in .NET projects

## How This Skill Works

The skill folder contains:

- `SKILL.md`: The steps, rules and constraints the agent follows.
- `references/`: Banner messages, findings, registration by platform, and the edition matrix.
- `scripts/`: The offline project scanner and the key validators.
- `evals/`: Agent-level test cases with prompts, sample projects and graders.

When a prompt mentions a Syncfusion license popup, trial banner, invalid key, or a watermark in an
exported file, the agent applies this skill in a fixed order:

1. **Capture the message.** The agent runs your project, opens every page that renders a Syncfusion
   component, and reads the exact banner text. It asks you only if it cannot capture the text itself.
2. **Scan the project.** `sf-license-doctor.mjs` reads the repository offline and looks for known
   causes, such as duplicate `ej2-base` copies, registration in the wrong place, late registration,
   a demo service URL, and a global key override.
3. **Fix in order.** The agent explains each finding, fixes critical issues first, and re-runs the scanner.
4. **Re-test the symptom.** A clean scan is not proof. The original banner or watermark must disappear.
5. **Validate the key.** The agent runs Syncfusion's validator on a key you paste into a temporary
   file. It reports one of: wrong version, expired, invalid, or valid.
6. **Hand over.** If one full pass does not solve the problem, the agent gives you a key-free support
   bundle to send to Syncfusion support.

Most failed licensing fixes repair the wrong layer. A new key does not help when the message comes
from a second copy of the license code, a demo web service URL, a missing edition, or registration
that runs too late. This skill checks the project first and the key last.

If the validator shows the key is the problem, the skill says so and stops. It cannot fix an invalid,
expired or wrong-edition key. You fix those in your Syncfusion account.

## What This Skill Covers

| Topic | Where to look |
| --- | --- |
| Web: React, Angular, Vue, JavaScript/CDN | [registration-by-platform.md](skills/syncfusion-license-doctor/references/registration-by-platform.md) |
| .NET: Blazor, ASP.NET Core, ASP.NET/MVC | [registration-by-platform.md](skills/syncfusion-license-doctor/references/registration-by-platform.md) |
| Desktop and mobile: WPF, WinForms, WinUI, UWP, .NET MAUI, Xamarin, Flutter | [registration-by-platform.md](skills/syncfusion-license-doctor/references/registration-by-platform.md) |
| Java, Document SDK and PDF Viewer SDK | [registration-by-platform.md](skills/syncfusion-license-doctor/references/registration-by-platform.md) |
| What each banner or error message means | [messages.md](skills/syncfusion-license-doctor/references/messages.md) |
| What each scanner finding means and how to fix it | [findings.md](skills/syncfusion-license-doctor/references/findings.md) |
| Which components need which edition | [edition-matrix.md](skills/syncfusion-license-doctor/references/edition-matrix.md) |
| Key validators for .NET and Windows | [validate-key-templates](skills/syncfusion-license-doctor/scripts/validate-key-templates/README.md) |

Flutter 18.3 and later, and `Syncfusion.Maui.Toolkit`, need no key. The skill does not add one.

## Run the Scanner Directly

The scanner is read-only, works offline and never prints keys.

```bash
node skills/syncfusion-license-doctor/scripts/sf-license-doctor.mjs <project-root> --message "<banner text>"
```

| Option | Purpose |
| --- | --- |
| `--message "<text>"` | The banner or error text you saw |
| `--symptom popup\|banner\|file-watermark\|ci-only\|after-upgrade` | Where the problem appears, when it is not obvious |
| `--json` | Machine-readable output |

## Key Handling

- The agent never asks for a key in chat and never prints one.
- For key validation, it creates an empty `.sf-license-check/syncfusion-license.txt` in your project.
  You paste your key into that file.
- The agent never copies a key out of your source or config files.
- It deletes `.sf-license-check/` after the check. Your own `syncfusion-license.txt` is never changed or deleted.
- It does not hide or suppress any licensing banner or watermark.


## License

This skill is provided as an educational resource for working with Syncfusion components. Syncfusion
components require a valid license key. To acquire a license, you can quote a purchase at
https://www.syncfusion.com/sales/pricing.
