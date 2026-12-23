# LYNZZX AI

One browser-accessible workspace combining the provider/model gateway capabilities of [Magpie](https://github.com/yetone/magpie) with the multi-agent chat and harness capabilities of [OpenMausBot](https://github.com/milind-soni/OpenMausBot).

## Target runtime

- Google Colab notebook
- Browser access through a temporary HTTPS tunnel
- One LYNZZX AI entry point and one unified interface
- Persistent user data should be stored in Google Drive; Colab runtimes are temporary

## Integration goals

### Magpie layer
- Unified provider and model catalogue
- Account/provider pooling and quota-aware routing where supported
- Routing groups and fallback
- OpenAI-compatible gateway endpoints
- Provider and agent configuration

### OpenMausBot layer
- Multi-bot / multi-agent conversations
- Per-agent model and instructions
- Harness server, approvals and tool execution
- Agent memory, tasks and connected-app integrations where supported
- Browser/computer capabilities only where the Colab runtime and security model support them

## Important runtime boundary

The upstream projects are not both simple Python web apps. Magpie is a Go gateway and OpenMausBot includes a Node.js harness plus an Electron desktop application. On Colab, the practical target is to run the headless services and expose a browser UI through a single LYNZZX AI entry point. Desktop-only functions, host-computer control, native integrations, and services requiring persistent local login sessions may not be available in Colab. These must be adapted or clearly marked rather than represented as working when they are not.

## Upstream projects and licenses

- Magpie — MIT. Preserve its copyright and license notice when redistributing its code.
- OpenMausBot — Apache-2.0 for its open-source core. Preserve its license and NOTICE/attribution requirements. Some enterprise features are separately licensed; do not copy or enable them without the applicable rights.

This repository is an integration project, not an official release of either upstream project.

## Status

Initial repository setup. Implementation and compatibility checks are tracked in subsequent commits.
