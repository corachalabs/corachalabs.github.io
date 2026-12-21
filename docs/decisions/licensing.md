# Licensing public software at Coracha Labs

Proposed 2026-12-21 · Effective on merge

## Decision

Coracha Labs chooses the GNU Affero General Public License, version 3 only
([AGPL-3.0-only](https://spdx.org/licenses/AGPL-3.0-only.html)), as the
default for original software in its public products. The first projects
to adopt this policy are [Kanban4Agents](https://github.com/corachalabs/kanban4agents)
and [Q4Agents](https://github.com/corachalabs/q4agents).

We want users of a modified service to be able to inspect its code.
Under section 13, if you modify the program and your version supports
remote interaction over a network, you must prominently offer all users
who interact with it that way access to the corresponding source of your
version at no charge.

## Scope

Check the license and notices in the revision you use. Each project
identifies the material it covers and includes the full license text.
Third-party materials keep their own terms. This decision does not
relicense the Labs website, site assets or trademarks.

The [contribution policy](contributions.md) explains how maintainers
decide which changes to accept in the project repositories.

## Warranty and AI agent actions

Each product README must include a visible disclaimer. Explain that we
provide the software as is, without warranty to the extent permitted by
applicable law. Link to sections 15–17 of the project's GNU AGPL v3
for the full warranty disclaimer and limitation of liability.

**Users are responsible for the actions they authorize AI agents and
other automated systems to take on their behalf.** Give an example
specific to the product. Explain how to limit permissions, review
proposed actions, verify results and keep recoverable backups before
using automation in production or other critical environments.

Keep this guidance separate from the license text. It adds no conditions
to the license.
