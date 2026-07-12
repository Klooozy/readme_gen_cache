# Destructive Command Guard Main

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/Lines-213 127-blue?style=for-the-badge" alt="Lines of Code">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Files-475-orange?style=for-the-badge" alt="Files">
</p>
## 📖 Overview

A comprehensive Rust project built with Next.js, Docker, Jest containing 475 files with 6917 functions and 22 classes. Features include authentication, error handling, testing.
## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Statistics](#-statistics)
- [Testing](#-testing)
- [License](#-license)

## ✨ Features

- ✅ Authentication
- ✅ Error Handling
- ✅ Testing
- ✅ CLI
- ✅ CI/CD
- ✅ Database
- ✅ Caching
- ✅ Logging
- ✅ API
- ✅ File Upload
- ✅ Email
- ✅ Search
- ✅ Validation
- ✅ Security
- ✅ Containerization
- ✅ Monitoring
- ✅ Async
- ✅ Payment
- ✅ Internationalization
- ✅ WebSocket

## 🛠️ Tech Stack

**Primary Language:** Rust

**Frameworks & Libraries:**
- Next.js
- Docker
- Jest
- Mocha
- PyTest
- JUnit
- jQuery
- Kubernetes
- GraphQL
- Bootstrap
- Echo
- TensorFlow
- Webpack

**Dependencies:**
- `Commit`
- `and`
- `scripts`
- `LazyFancyRegex`
- `from`
- `json`
- `sys`
- `forms`
- `std`
- `criterion`
- `destructive_command_guard`
- `os`
- `child_process`
- `regex`
- `regex_automata`
- *... and 107 more*

## 📁 Project Structure

```
└── destructive_command_guard-main/
    ├── .beads/
    │   ├── README.md
    │   ├── agent_mail.txt
    │   ├── config.yaml
    │   └── metadata.json
    ├── .config/
    │   └── nextest.toml
    ├── .github/
    │   ├── ISSUE_TEMPLATE/
    │   │   ├── config.yml
    │   │   ├── false_negative.yml
    │   │   ├── false_positive.yml
    │   │   └── new_pack_request.yml
    │   ├── workflows/
    │   │   ├── acfs-checksums-dispatch.yml
    │   │   ├── bench.yml
    │   │   ├── ci.yml
    │   │   ├── cli-version-audit.yml
    │   │   ├── dcg-scan.yml
    │   │   ├── dist.yml
    │   │   ├── history-e2e.yml
    │   │   ├── notify-acfs.yml
    │   │   ├── release-automation.yml
    │   │   └── scan.yml
    │   └── dependabot.yml
    ├── action/
    │   ├── README.md
    │   └── action.yml
    ├── agent_baseline/
    │   ├── doctor.json
    │   ├── explain.json
    │   ├── help.txt
    │   └── test_deny.json
    ├── benches/
    │   ├── codex_deny.rs
    │   ├── heredoc_perf.rs
    │   ├── hook_latency.rs
    │   └── regex_automata_comparison.rs
    ├── docs/
    │   ├── architecture/
    │   │   └── pack-design.md
    │   ├── design/
    │   │   └── rule-metrics-struct-mapping.md
    │   ├── json-schema/
    │   │   ├── error.json
    │   │   ├── hook-output.json
    │   │   ├── scan-results.json
    │   │   └── stats-output.json
    │   ├── packs/
    │   │   ├── README.md
    │   │   ├── apigateway.md
    │   │   ├── backup.md
    │   │   ├── cdn.md
    │   │   ├── cicd.md
    │   │   ├── cloud.md
    │   │   ├── containers.md
    │   │   ├── core.md
    │   │   ├── database.md
    │   │   ├── dns.md
    │   │   ├── email.md
    │   │   ├── featureflags.md
    │   │   ├── infrastructure.md
    │   │   ├── kubernetes.md
    │   │   ├── loadbalancer.md
    │   │   ├── messaging.md
    │   │   ├── monitoring.md
    │   │   ├── package_managers.md
    │   │   ├── payment.md
    │   │   ├── platform.md
    │   │   ├── remote.md
    │   │   ├── search.md
    │   │   ├── secrets.md
    │   │   ├── storage.md
    │   │   ├── strict_git.md
    │   │   ├── system.md
    │   │   └── windows.md
    │   ├── planning/
    │   │   ├── AGENT_FRIENDLINESS_REPORT.md
    │   │   ├── DCG_IMPROVEMENT_PLAN__OPUS.md
    │   │   ├── DGC_IMPROVEMENT_PLAN__GPT.md
    │   │   ├── RESEARCH_FINDINGS.md
    │   │   ├── TOON_INTEGRATION_BRIEF.md
    │   │   └── UPGRADE_LOG.md
    │   ├── scan/
    │   │   ├── dockerfile-extractor-v1-spec.md
    │   │   ├── github-actions-extractor-v1-spec.md
    │   │   └── makefile-extractor-v1-spec.md
    │   ├── adr-001-heredoc-scanning.md
    │   ├── adr-002-robot-mode-api.md
    │   ├── agents.md
    │   ├── allow-once-usage.md
    │   ├── canonical-corpus-invariants.md
    │   ├── cli-versions.yaml
    │   ├── codex-integration.md
    │   ├── configuration.md
    │   ├── coverage-audit-baseline.md
    │   ├── coverage_audit.md
    │   ├── custom-packs.md
    │   ├── decision-dfa-backend.md
    │   ├── design-2cu-false-positive-reduction.md
    │   ├── design-allow-once-short-code.md
    │   ├── design-lazy-pack-registry.md
    │   ├── graduated-response.md
    │   ├── heredoc-error-messages.md
    │   ├── pack-expansion-guide.md
    │   ├── pack-expansion-index.md
    │   ├── pack-implementation-checklist.md
    │   ├── pack-maintenance.md
    │   ├── pack-task-template.md
    │   ├── pack-testing-guide.md
    │   ├── pack.schema.yaml
    │   ├── pattern-library-design.md
    │   ├── pattern_audit.md
    │   ├── patterns.md
    │   ├── pi-integration.md
    │   ├── regex-automata-decision-memo.md
    │   ├── regex-automata-feasibility-report.md
    │   ├── rich-rust-integration-plan.md
    │   ├── scan-precommit-guide.md
    │   ├── security-model.md
    │   ├── security.md
    │   ├── tier-dependency-strategy.md
    │   ├── troubleshooting.md
    │   └── windows.md
    ├── examples/
    │   └── packs/
    │       └── example.yaml
    ├── fuzz/
    │   ├── fuzz_targets/
    │   │   ├── ast_matcher_fuzz.rs
    │   │   ├── fuzz_context.rs
    │   │   ├── fuzz_evaluate.rs
    │   │   ├── fuzz_heredoc_extract.rs
    │   │   ├── fuzz_heredoc_language.rs
    │   │   ├── fuzz_heredoc_trigger.rs
    │   │   ├── fuzz_hook_input.rs
    │   │   ├── fuzz_normalize.rs
    │   │   ├── fuzz_scan_extractors.rs
    │   │   ├── fuzz_shell_extract.rs
    │   │   └── heredoc_fuzz.rs
    │   └── Cargo.toml
    ├── patches/
    │   └── uring-fs/
    │       ├── src/
    │       │   ├── file.txt
    │       │   └── lib.rs
    │       └── Cargo.toml
    ├── perf/
    │   └── baselines/
    │       ├── 2026-01-09-notes.json
    │       ├── 2026-01-10-current.json
    │       ├── 2026-01-11-after-lazy.json
    │       ├── 2026-01-11-current.json
    │       └── README.md
    ├── scripts/
    │   ├── templates/
    │   │   └── test_pack.sh
    │   ├── audit_patterns.py
    │   ├── check_benchmark_budgets.sh
    │   ├── check_cli_versions.sh
    │   ├── coverage.sh
    │   ├── e2e_codex.sh
    │   ├── e2e_destructive_equivalents.sh
    │   ├── e2e_test.sh
    │   ├── perf_baseline.py
    │   ├── scan_gitdiff_e2e.sh
    │   ├── scan_precommit_e2e.sh
    │   ├── scan_regression.sh
    │   ├── test-quick.sh
    │   └── verify_memtest.sh
    ├── src/
    │   ├── history/
    │   │   ├── mod.rs
    │   │   └── schema.rs
    │   ├── output/
    │   │   ├── console.rs
    │   │   ├── denial.rs
    │   │   ├── escalation.rs
    │   │   ├── mod.rs
    │   │   ├── progress.rs
    │   │   ├── rich_theme.rs
    │   │   ├── suggestions.rs
    │   │   ├── tables.rs
    │   │   ├── test.rs
    │   │   ├── theme.rs
    │   │   └── tree.rs
    │   ├── packs/
    │   │   ├── apigateway/
    │   │   │   ├── apigee.rs
    │   │   │   ├── aws.rs
    │   │   │   ├── kong.rs
    │   │   │   └── mod.rs
    │   │   ├── backup/
    │   │   │   ├── borg.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── rclone.rs
    │   │   │   ├── restic.rs
    │   │   │   └── velero.rs
    │   │   ├── cdn/
    │   │   │   ├── cloudflare_workers.rs
    │   │   │   ├── cloudfront.rs
    │   │   │   ├── fastly.rs
    │   │   │   └── mod.rs
    │   │   ├── cicd/
    │   │   │   ├── circleci.rs
    │   │   │   ├── github_actions.rs
    │   │   │   ├── gitlab_ci.rs
    │   │   │   ├── jenkins.rs
    │   │   │   └── mod.rs
    │   │   ├── cloud/
    │   │   │   ├── aws.rs
    │   │   │   ├── azure.rs
    │   │   │   ├── gcp.rs
    │   │   │   └── mod.rs
    │   │   ├── containers/
    │   │   │   ├── compose.rs
    │   │   │   ├── docker.rs
    │   │   │   ├── mod.rs
    │   │   │   └── podman.rs
    │   │   ├── core/
    │   │   │   ├── filesystem.rs
    │   │   │   ├── git.rs
    │   │   │   └── mod.rs
    │   │   ├── database/
    │   │   │   ├── mod.rs
    │   │   │   ├── mongodb.rs
    │   │   │   ├── mysql.rs
    │   │   │   ├── postgresql.rs
    │   │   │   ├── redis.rs
    │   │   │   ├── sqlite.rs
    │   │   │   └── supabase.rs
    │   │   ├── dns/
    │   │   │   ├── cloudflare.rs
    │   │   │   ├── generic.rs
    │   │   │   ├── mod.rs
    │   │   │   └── route53.rs
    │   │   ├── email/
    │   │   │   ├── mailgun.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── postmark.rs
    │   │   │   ├── sendgrid.rs
    │   │   │   └── ses.rs
    │   │   ├── featureflags/
    │   │   │   ├── flipt.rs
    │   │   │   ├── launchdarkly.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── split.rs
    │   │   │   └── unleash.rs
    │   │   ├── infrastructure/
    │   │   │   ├── ansible.rs
    │   │   │   ├── atmos.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── pulumi.rs
    │   │   │   └── terraform.rs
    │   │   ├── kubernetes/
    │   │   │   ├── helm.rs
    │   │   │   ├── kubectl.rs
    │   │   │   ├── kustomize.rs
    │   │   │   └── mod.rs
    │   │   ├── loadbalancer/
    │   │   │   ├── elb.rs
    │   │   │   ├── haproxy.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── nginx.rs
    │   │   │   └── traefik.rs
    │   │   ├── messaging/
    │   │   │   ├── kafka.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── nats.rs
    │   │   │   ├── rabbitmq.rs
    │   │   │   └── sqs_sns.rs
    │   │   ├── monitoring/
    │   │   │   ├── datadog.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── newrelic.rs
    │   │   │   ├── pagerduty.rs
    │   │   │   ├── prometheus.rs
    │   │   │   └── splunk.rs
    │   │   ├── package_managers/
    │   │   │   └── mod.rs
    │   │   ├── payment/
    │   │   │   ├── braintree.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── square.rs
    │   │   │   └── stripe.rs
    │   │   ├── platform/
    │   │   │   ├── github.rs
    │   │   │   ├── gitlab.rs
    │   │   │   ├── kamal.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── modal.rs
    │   │   │   └── railway.rs
    │   │   ├── remote/
    │   │   │   ├── mod.rs
    │   │   │   ├── rsync.rs
    │   │   │   ├── scp.rs
    │   │   │   └── ssh.rs
    │   │   ├── safe/
    │   │   │   └── mod.rs
    │   │   ├── search/
    │   │   │   ├── algolia.rs
    │   │   │   ├── elasticsearch.rs
    │   │   │   ├── meilisearch.rs
    │   │   │   ├── mod.rs
    │   │   │   └── opensearch.rs
    │   │   ├── secrets/
    │   │   │   ├── aws_secrets.rs
    │   │   │   ├── doppler.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── onepassword.rs
    │   │   │   └── vault.rs
    │   │   ├── storage/
    │   │   │   ├── azure_blob.rs
    │   │   │   ├── gcs.rs
    │   │   │   ├── minio.rs
    │   │   │   ├── mod.rs
    │   │   │   └── s3.rs
    │   │   ├── strict_git/
    │   │   │   └── mod.rs
    │   │   ├── system/
    │   │   │   ├── disk.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── permissions.rs
    │   │   │   └── services.rs
    │   │   ├── windows/
    │   │   │   ├── filesystem.rs
    │   │   │   ├── misc.rs
    │   │   │   ├── mod.rs
    │   │   │   ├── powershell.rs
    │   │   │   └── system.rs
    │   │   ├── external.rs
    │   │   ├── mod.rs
    │   │   ├── regex_engine.rs
    │   │   ├── test_helpers.rs
    │   │   └── test_template.rs
    │   ├── agent.rs
    │   ├── allowlist.rs
    │   ├── ast_matcher.rs
    │   ├── cli.rs
    │   ├── confidence.rs
    │   ├── config.rs
    │   ├── context.rs
    │   ├── error_codes.rs
    │   ├── evaluator.rs
    │   ├── exit_codes.rs
    │   ├── git.rs
    │   ├── heredoc.rs
    │   ├── highlight.rs
    │   ├── hook.rs
    │   ├── interactive.rs
    │   ├── lib.rs
    │   ├── logging.rs
    │   ├── main.rs
    │   ├── mcp.rs
    │   ├── normalize.rs
    │   ├── pending_exceptions.rs
    │   ├── perf.rs
    │   ├── rebase_recovery.rs
    │   ├── sarif.rs
    │   ├── scan.rs
    │   ├── session.rs
    │   ├── simulate.rs
    │   ├── stats.rs
    │   ├── suggest.rs
    │   ├── suggestions.rs
    │   ├── trace.rs
    │   └── update.rs
    ├── tests/
    │   ├── common/
    │   │   ├── db.rs
    │   │   ├── fixtures.rs
    │   │   ├── logging.rs
    │   │   └── mod.rs
    │   ├── corpus/
    │   │   ├── bypass_attempts/
    │   │   │   ├── heredoc_inline.toml
    │   │   │   ├── obfuscation.toml
    │   │   │   └── wrappers.toml
    │   │   ├── edge_cases/
    │   │   │   ├── boundaries.toml
    │   │   │   ├── future_packs.toml
    │   │   │   ├── multi_segment.toml
    │   │   │   ├── quoting.toml
    │   │   │   ├── regex_worst_case.toml
    │   │   │   └── unicode.toml
    │   │   ├── false_positives/
    │   │   │   ├── git_safe.toml
    │   │   │   ├── heredoc_data.toml
    │   │   │   ├── non_execution.toml
    │   │   │   ├── other_safe.toml
    │   │   │   ├── rm_safe.toml
    │   │   │   └── substring_safe.toml
    │   │   ├── true_positives/
    │   │   │   ├── git_destructive.toml
    │   │   │   └── rm_destructive.toml
    │   │   ├── README.md
    │   │   └── canonical.toml
    │   ├── e2e/
    │   │   ├── fixtures/
    │   │   │   ├── commands/
    │   │   │   │   ├── dangerous.txt
    │   │   │   │   ├── edge_cases.txt
    │   │   │   │   ├── heredocs.txt
    │   │   │   │   └── safe.txt
    │   │   │   └── configs/
    │   │   │       ├── agent_profiles.toml
    │   │   │       ├── full_featured.toml
    │   │   │       ├── git_awareness.toml
    │   │   │       ├── graduated_response.toml
    │   │   │       ├── minimal.toml
    │   │   │       ├── path_specific.toml
    │   │   │       └── temporary_rules.toml
    │   │   ├── framework.rs
    │   │   ├── logging.rs
    │   │   ├── mod.rs
    │   │   ├── robot_mode_test.sh
    │   │   ├── run_agent_e2e.sh
    │   │   ├── run_history_e2e.sh
    │   │   ├── run_install_e2e.sh
    │   │   ├── run_tui_e2e.sh
    │   │   ├── run_update_e2e.sh
    │   │   └── test_doctor_install_uninstall.sh
    │   ├── fixtures/
    │   │   ├── scan/
    │   │   │   ├── .github/
    │   │   │   │   └── workflows/
    │   │   │   │       └── test.yml
    │   │   │   ├── expected_output.json
    │   │   │   └── shell_commands.sh
    │   │   ├── scenarios/
    │   │   │   ├── backup_rotation.sh
    │   │   │   ├── backup_rotation.yaml
    │   │   │   ├── ci_cd_deploy.sh
    │   │   │   ├── cicd_deploy.yaml
    │   │   │   ├── cloud_aws.yaml
    │   │   │   ├── container_docker.yaml
    │   │   │   ├── database_migration.yaml
    │   │   │   ├── database_postgresql.yaml
    │   │   │   ├── db_migration.sh
    │   │   │   ├── messaging_kafka.yaml
    │   │   │   ├── search_elasticsearch.yaml
    │   │   │   ├── secrets_vault.yaml
    │   │   │   └── storage_s3.yaml
    │   │   ├── destructive_commands.yaml
    │   │   ├── edge_cases.yaml
    │   │   └── safe_commands.yaml
    │   ├── golden/
    │   │   ├── artifacts/
    │   │   │   ├── explain/
    │   │   │   │   ├── destructive_git_reset.json
    │   │   │   │   ├── heredoc_python_rmtree.json
    │   │   │   │   └── safe_git_status.json
    │   │   │   ├── scan/
    │   │   │   │   └── representative_corpus.json
    │   │   │   └── version/
    │   │   │       └── version.json
    │   │   ├── hook/
    │   │   │   ├── allow_simple.json
    │   │   │   ├── deny_filesystem.json
    │   │   │   ├── deny_git.json
    │   │   │   └── deny_git_reset.json
    │   │   └── robot/
    │   │       ├── allow_git_status.json
    │   │       ├── allow_simple.json
    │   │       ├── deny_filesystem.json
    │   │       ├── deny_git_force_push.json
    │   │       └── deny_git_reset.json
    │   ├── install/
    │   │   └── test_helper.bash
    │   ├── scripts/
    │   │   ├── run_e2e_tests.sh
    │   │   └── setup_test_env.sh
    │   ├── agent_exit_codes.rs
    │   ├── agent_hook_output.rs
    │   ├── agent_json_format.rs
    │   ├── agent_profile_comprehensive.rs
    │   ├── allowlist_command_tests.rs
    │   ├── cli_e2e.rs
    │   ├── codex_hook_protocol.rs
    │   ├── confidence_scoring.rs
    │   ├── config_error_repro.rs
    │   ├── config_schema_drift.rs
    │   ├── config_toggles_e2e.rs
    │   ├── containers_pack_comprehensive.rs
    │   ├── coverage_threshold_docs.rs
    │   ├── debug_heredoc_extraction.rs
    │   ├── disk_tests.rs
    │   ├── doc_allow_once_consistency.rs
    │   ├── doc_pack_list_consistency.rs
    │   ├── e2e_real_service.rs
    │   ├── env_s_repro.rs
    │   ├── external_pack_validation.rs
    │   ├── fast_path_verification.rs
    │   ├── generate_pack_docs.rs
    │   ├── git_bypass.rs
    │   ├── golden_artifacts.rs
    │   ├── golden_isomorphism.rs
    │   ├── golden_json_tests.rs
    │   ├── graduated_response.rs
    │   ├── heredoc_pack_gap.rs
    │   ├── history_full_flow.rs
    │   ├── history_integration.rs
    │   ├── json_schema_conformance.rs
    │   ├── memory_tests.rs
    │   ├── output_snapshots.rs
    │   ├── pattern_audit.rs
    │   ├── permissions_tests.rs
    │   ├── rebase_recovery_e2e.rs
    │   ├── regression_corpus.rs
    │   ├── regression_heredoc_masking.rs
    │   ├── regression_path_anchors.rs
    │   ├── repro_binary_bypass.rs
    │   ├── repro_comment_fp.rs
    │   ├── repro_context_bypass.rs
    │   ├── repro_context_depth.rs
    │   ├── repro_context_tokenizer.rs
    │   ├── repro_echo_fp.rs
    │   ├── repro_env_parsing.rs
    │   ├── repro_git_bypasses.rs
    │   ├── repro_heredoc_indent.rs
    │   ├── repro_inline_bypass.rs
    │   ├── repro_line_continuation_bypass.rs
    │   ├── repro_line_continuation_split.rs
    │   ├── repro_newline_separator.rs
    │   ├── repro_normalization_bypass.rs
    │   ├── repro_redirection_bypass.rs
    │   ├── repro_restic_quoted.rs
    │   ├── repro_rm_multi_arg.rs
    │   ├── repro_safe_pattern_bypass.rs
    │   ├── repro_windows_exe.rs
    │   ├── repro_wrapper_bypass.rs
    │   ├── robot_mode.rs
    │   ├── scan_extractor_docs.rs
    │   ├── scan_extractor_integration.rs
    │   ├── security_regressions.rs
    │   ├── security_regressions_v2.rs
    │   ├── security_regressions_v3.rs
    │   ├── session_tracking.rs
    │   ├── stdin_batch_mode.rs
    │   ├── suggest_allowlist_e2e.rs
    │   ├── suggestion_integration.rs
    │   ├── suggestion_scoring.rs
    │   ├── temporary_allowlist_tests.rs
    │   ├── test_command.rs
    │   ├── test_explanations.rs
    │   ├── tui_e2e.rs
    │   └── update_rollback.rs
    ├── AGENTS.md
    ├── CHANGELOG.md
    ├── Cargo.toml
    ├── SKILL.md
    ├── build.rs
    ├── codecov.yml
    ├── config.schema.json
    ├── install.sh
    ├── rust-toolchain.toml
    └── uninstall.sh
```

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/username/project.git

# Navigate to the project directory
cd project

# Build the project
cargo build --release
```
## 💻 Usage

### Quick Start

```bash
cargo run
```

### Example

```markdown
# Beads - AI-Native Issue Tracking
Welcome to Beads! This repository uses **Beads** for issue tracking - a modern, AI-native tool designed to live directly in your codebase alongside your code.
## What is Beads?
Beads is issue tracking that lives in your repo, making it perfect for AI coding agents and developers who want their issues close to their code. No web UI required - everything works through the CLI and integrates seamlessly with git.
**Learn more:** [github.com/steveyegge/beads](https://github.com/steveyegge/beads)
## Quick Start
### Essential Commands
```bash
# Create new issues
bd create "Add user authentication"
```

## 📊 Statistics

| Metric | Value |
|--------|-------|
| Total Files | 475 |
| Total Lines | 242 383 |
| Code Lines | 213 127 |
| Comment Lines | 29 256 |
| Functions | 6917 |
| Classes | 22 |
| Languages Used | 9 |
| Frameworks | 13 |
| Code/Total Ratio | 87.9% |
| Has Tests | ✅ |
| Has Documentation | ✅ |

### Language Breakdown

```
Rust            ███████████ 55.8%
Markdown        ███ 16.8%
YAML            █ 7.4%
TOML            █ 6.3%
JSON            █ 5.9%
Shell           █ 5.7%
TXT              1.5%
Python           0.4%
Bash             0.2%
```

## 🧪 Testing

This project includes a comprehensive test suite. To run tests:

```bash
# Run your test suite
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made with ❤️ using <a href="https://github.com">Synopsi.ai</a>
</p>

<p align="center">
  ⭐️ If you find this project useful, please consider giving it a star!
</p>
