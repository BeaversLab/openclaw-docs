---
summary: "Secrets management: SecretRefs, providers, the shared secret store, and how to remove plaintext credentials"
read_when:
  - Configuring SecretRefs for provider credentials and SQLite auth-profile refs
  - Storing team-wide secrets and environment values in the shared SQLite store
  - Operating secrets reload, audit, configure, and apply safely in production
  - Understanding startup fail-fast, inactive-surface filtering, and last-known-good behavior
title: "Secrets management"
sidebarTitle: "Secrets management"
---

A SecretRef points to a credential in an environment variable, a file, a password manager, or OpenClaw's own store, so that the credential does not have to be in your configuration.

<Note>
SecretRefs are optional for each credential. Plaintext still works.
</Note>

<Warning>
Agents can read plaintext credentials in files they can open, such as `openclaw.json`, `.env`, old auth-profile files, and `agents/*/agent/models.json`. Move every supported credential, then check that `openclaw secrets audit --check` finds none.
</Warning>

## Secrets pages

| Page                                                                             | Read it when                                                                                |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| [Secrets runtime model](/en/gateway/secrets/runtime-model)                          | You want to know when secrets are resolved and what agents can see.                         |
| [SecretRef contract and provider config](/en/gateway/secrets/secretref-contract)    | You are writing a SecretRef or configuring an env, file, exec, or store provider.           |
| [Shared secret store and egress proxy](/en/gateway/secrets/secret-store-and-egress) | You want to store secrets in OpenClaw, use the egress proxy, or read API keys from files.   |
| [Secrets integration examples](/en/gateway/secrets/integration-examples)            | You use 1Password, Bitwarden, Vault, pass, or sops, or need secrets for MCP or sandbox SSH. |
| [Secrets operations and behavior](/en/gateway/secrets/operations)                   | You are migrating, auditing, reloading, or troubleshooting secrets.                         |

## Where each section moved

Links to the old single-page version lead to these pages.

- <a id="runtime-model" />[Runtime model](/en/gateway/secrets/runtime-model#runtime-model)
- <a id="egress-time-injection-(sentinels)" />[Egress-time injection (sentinels)](/en/gateway/secrets/runtime-model#egress-time-injection-sentinels)
- <a id="agent-access-boundary" />[Agent-access boundary](/en/gateway/secrets/runtime-model#agent-access-boundary)
- <a id="active-surface-filtering" />[Active-surface filtering](/en/gateway/secrets/runtime-model#active-surface-filtering)
- <a id="gateway-auth-surface-diagnostics" />[Gateway auth surface diagnostics](/en/gateway/secrets/runtime-model#gateway-auth-surface-diagnostics)
- <a id="onboarding-reference-preflight" />[Onboarding reference preflight](/en/gateway/secrets/runtime-model#onboarding-reference-preflight)
- <a id="secretref-contract" />[SecretRef contract](/en/gateway/secrets/secretref-contract#secretref-contract)
- <a id="provider-config" />[Provider config](/en/gateway/secrets/secretref-contract#provider-config)
- <a id="shared-secret-store" />[Shared secret store](/en/gateway/secrets/secret-store-and-egress#shared-secret-store)
- <a id="secret-egress-proxy" />[Secret egress proxy](/en/gateway/secrets/secret-store-and-egress#secret-egress-proxy)
- <a id="traffic-allowlist" />[Traffic allowlist](/en/gateway/secrets/secret-store-and-egress#traffic-allowlist)
- <a id="file-backed-api-keys" />[File-backed API keys](/en/gateway/secrets/secret-store-and-egress#file-backed-api-keys)
- <a id="exec-integration-examples" />[Exec integration examples](/en/gateway/secrets/integration-examples#exec-integration-examples)
- <a id="mcp-server-environment-variables" />[MCP server environment variables](/en/gateway/secrets/integration-examples#mcp-server-environment-variables)
- <a id="sandbox-ssh-auth-material" />[Sandbox SSH auth material](/en/gateway/secrets/integration-examples#sandbox-ssh-auth-material)
- <a id="supported-credential-surface" />[Supported credential surface](/en/gateway/secrets/operations#supported-credential-surface)
- <a id="required-behavior-and-precedence" />[Required behavior and precedence](/en/gateway/secrets/operations#required-behavior-and-precedence)
- <a id="activation-triggers" />[Activation triggers](/en/gateway/secrets/operations#activation-triggers)
- <a id="degraded-and-recovered-signals" />[Degraded and recovered signals](/en/gateway/secrets/operations#degraded-and-recovered-signals)
- <a id="command-path-resolution" />[Command-path resolution](/en/gateway/secrets/operations#command-path-resolution)
- <a id="audit-and-configure-workflow" />[Audit and configure workflow](/en/gateway/secrets/operations#audit-and-configure-workflow)
- <a id="one-way-safety-policy" />[One-way safety policy](/en/gateway/secrets/operations#one-way-safety-policy)
- <a id="legacy-auth-compatibility-notes" />[Legacy auth compatibility notes](/en/gateway/secrets/operations#legacy-auth-compatibility-notes)
- <a id="control-ui" />[Control UI](/en/gateway/secrets/operations#control-ui)
- <a id="egress-time-injection-sentinels" />[Egress-time injection (sentinels)](/en/gateway/secrets/runtime-model#egress-time-injection-sentinels)
- <a id="examples-of-inactive-surfaces" />[Examples of inactive surfaces](/en/gateway/secrets/runtime-model#examples-of-inactive-surfaces)
- <a id="env" />[env](/en/gateway/secrets/secretref-contract#env)
- <a id="file" />[file](/en/gateway/secrets/secretref-contract#file)
- <a id="exec" />[exec](/en/gateway/secrets/secretref-contract#exec)
- <a id="store" />[store](/en/gateway/secrets/secretref-contract#store)
- <a id="env-provider" />[Env provider](/en/gateway/secrets/secretref-contract#env-provider)
- <a id="file-provider" />[File provider](/en/gateway/secrets/secretref-contract#file-provider)
- <a id="exec-provider" />[Exec provider](/en/gateway/secrets/secretref-contract#exec-provider)
- <a id="store-provider" />[Store provider](/en/gateway/secrets/secretref-contract#store-provider)
- <a id="1password" />[1Password](/en/gateway/secrets/integration-examples#1password)
- <a id="bitwarden-secrets-manager-openclawverbatim568end" />[Bitwarden Secrets Manager (`bws`)](/en/gateway/secrets/integration-examples#bitwarden-secrets-manager-bws)
- <a id="hashicorp-vault-cli" />[HashiCorp Vault CLI](/en/gateway/secrets/integration-examples#hashicorp-vault-cli)
- <a id="password-store-openclawverbatim579end" />[password-store (`pass`)](/en/gateway/secrets/integration-examples#password-store-pass)
- <a id="sops" />[sops](/en/gateway/secrets/integration-examples#sops)
- <a id="strict-command-paths" />[Strict command paths](/en/gateway/secrets/operations#strict-command-paths)
- <a id="read-only-command-paths" />[Read-only command paths](/en/gateway/secrets/operations#read-only-command-paths)
- <a id="audit-current-state" />[Audit current state](/en/gateway/secrets/operations#audit-current-state)
- <a id="configure-and-apply-secretrefs" />[Configure and apply SecretRefs](/en/gateway/secrets/operations#configure-and-apply-secretrefs)
- <a id="re-audit" />[Re-audit](/en/gateway/secrets/operations#re-audit)
- <a id="secrets-audit" />[secrets audit](/en/gateway/secrets/operations#secrets-audit)
- <a id="secrets-configure" />[secrets configure](/en/gateway/secrets/operations#secrets-configure)
- <a id="secrets-apply" />[secrets apply](/en/gateway/secrets/operations#secrets-apply)

## Related

- [Authentication](/en/gateway/authentication) - auth setup
- [CLI: secrets](/en/cli/secrets) - CLI commands
- [Vault SecretRefs](/en/plugins/vault) - HashiCorp Vault provider setup
- [Environment Variables](/en/help/environment) - environment precedence
- [SecretRef Credential Surface](/en/reference/secretref-credential-surface) - credential surface
- [Secrets Apply Plan Contract](/en/gateway/secrets-plan-contract) - plan contract details
- [Security](/en/gateway/security) - security posture
- [Configuration reference](/en/gateway/configuration-reference) - where each secrets and env setting is documented
- [Ask user](/en/tools/ask-user) - asking the operator a non-secret question; never answer it with a credential, use the masked `secrets` tool for those
- [Auth credential semantics](/en/auth-credential-semantics) - the shared rules for auth profile ordering and runtime credential resolution
