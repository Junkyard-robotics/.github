# Security policy

This policy applies to every repository in the Junkyard-robotics organization
unless the repository has its own `SECURITY.md`.

## Supported versions

The projects are in early development and have no releases yet. Only the
current `main` branch of each repository receives fixes.

## Reporting a vulnerability

Please do not report security problems in public issues, discussions or pull
requests.

Report them privately through GitHub: open the repository concerned, go to the
**Security** tab and choose **Report a vulnerability**
([GitHub documentation](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)).
Only the maintainers can read the report.

If the **Report a vulnerability** button is not shown, open a public issue that
says only that you have a security report and asks for a private channel. Do
not include any details in it.

Please include what is affected (repository, file, command or page), how to
reproduce it, and what an attacker could do with it.

## What to expect

We will acknowledge the report, keep you informed while we work on a fix, and
credit you in the advisory unless you prefer otherwise.

## Scope

In scope: the code in these repositories, their build and CI configuration,
and the static sites published from them (for example a crafted page or data
file that runs script in a visitor's browser, or a command that can be made to
read or write outside its project folder).

Out of scope: the physical behaviour of a mechanism or model. The projects
compute kinematics and estimate motion from video; values are not checked for
strength, fit or manufacture, and that is documented, not a vulnerability.
