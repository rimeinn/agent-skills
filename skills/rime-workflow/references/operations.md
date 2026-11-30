# Rime Operations Reference

Load this file only when the task needs log locations, troubleshooting commands, or sync setup details.

Core behavior below was checked against local librime `master` (`ecc42fd5`). Source paths are relative to the librime repository; frontend defaults require separate evidence.

## Log Locations

This core uses spdlog when built with `ENABLE_LOGGING`. The frontend supplies logging settings through `RimeTraits.app_name`, `min_log_level`, and `log_dir` to `rime_get_api()->setup(&traits)`. Core initializes logging there only when `app_name` is provided; legacy `RimeSetupLogging(app_name)` is a separate, deprecated entry point. Repeated logging initialization does not reconfigure the existing logger.

| Core setting | Behavior in this revision |
|--------------|---------------------------|
| `log_dir == NULL` | Tries `std::filesystem::temp_directory_path()`, then the current working directory, stopping at the first directory where all severity files can be opened |
| Nonempty `log_dir` | Tries that directory, creating it as needed; there is no additional directory fallback for an explicit path |
| `log_dir == ""` or no usable file sink | Logs to stderr on non-Android builds; Android uses logcat, with optional stderr mirroring |
| `min_log_level` | 0: INFO, 1: WARNING, 2: ERROR, 3: FATAL |

File names are `<app_name>.<YYYYMMDD>.<pid>.<INFO|WARNING|ERROR|FATAL>.log`. Links named `<app_name>.INFO`, `<app_name>.WARNING`, etc. point to the opened files when link creation succeeds; Windows tries a hard link if a symlink fails. INFO files also receive higher-severity messages, subject to `min_log_level`. The initialized logger uses spdlog's full pattern with bracketed level names, not a guaranteed leading `I`/`W`/`E` prefix. Logging before initialization falls back to a short stderr format; a build with logging disabled has no core log output.

For Weasel, Squirrel, fcitx5-macos, iBus Rime, and fcitx5-rime, inspect the frontend's actual setup arguments or installed frontend documentation. This core alone does not establish `%TEMP%\rime.weasel\`, `$TMPDIR/rime.squirrel/`, `/tmp/Fcitx5.log`, or `$XDG_RUNTIME_DIR/rime.*` as their default log locations. Framework/frontend logs may also be separate from librime logs.

## Useful Searches

```bash
# Errors and warnings
grep -Ei '\[(warning|error|critical)\]|^[EWF][[:space:]]' "$RIME_LOG"

# Deployment and build messages
grep -Ei 'deploy|build|load' "$RIME_LOG"

# One schema or dictionary
grep -E 'luna_pinyin|schema_id' "$RIME_LOG"
```

Set `RIME_LOG` to an actual log file or severity link first; it is a shell variable used by these examples, not a core environment setting. Adjust the severity filter if a frontend replaces the formatter.

## Common Problems

| Symptom | Check |
|---------|-------|
| Configuration changes have no effect | Redeploy, then inspect the resolved staging/prebuilt YAML; check whether an explicit root `__patch` suppressed the automatic custom patch |
| Schema does not appear | Effective deployed `default.yaml` `schema_list`, schema resource filename/ID, and YAML parse errors |
| Candidates are empty | Dictionary resource/source/header consistency, table/prism output, spelling algebra, segment tags, and logs; core has no explicit dictionary-name equality check |
| No dictionary binary in user `build/` | Actual `staging_dir`, fallback `prebuilt_data_dir`, configured prism name, and whether a prebuilt resource was reused |
| `packs` words cannot be input | Explicit codes must use the primary dictionary's syllabary; only entries needing automatic encoding require usable word/code mappings in the pack and its imports. Check per-pack errors, not only overall deployment status |
| Switch state is not remembered | `reset` applies on engine initialization/schema application; persistence depends on `switcher/save_options` and saved `user.yaml` values. Menu operations can save them; arbitrary option changes do not automatically do so |
| Lua code does not run | Confirm the Lua plugin is available, then check its own loading rules and YAML references; core alone does not define Lua file layout or reload behavior |

## Sync Setup

Core reads sync settings directly from `<user_data_dir>/installation.yaml` in `InstallationUpdate::Run`; this is not the compiled configuration/custom-patch path.

Setup and scope:

1. Keep each installation's `installation_id` unique and stable. Core generates a UUID when it is missing or empty; it need not be replaced with a descriptive platform name, and the same platform name on two devices would collide in the backup directory.
2. Set `sync_dir` to a concrete path for a directory shared by an external file-sync service. Core defaults to `<user_data_dir>/sync` when the setting is absent. It does not expand shell variables or `~`, and it does not upload files to a cloud provider.
3. `backup_config_files` defaults to true. Setting it to false skips the configuration-file backup task; user-dictionary synchronization still runs. Backups copy top-level `.yaml` and `.txt` files only, skip generated/customized YAML carrying the `customization` marker except `.custom.yaml`, and do not recurse into subdirectories or back up all Lua/OpenCC/binary data.
4. Trigger synchronization through the frontend's supported command or `rime_get_api()->sync_user_data()` after deployer components are available. The implementation clears all sessions, queues `installation_update`, `backup_config_files`, and `user_dict_sync`, then starts maintenance. With threading enabled, its return value reports starting the work, not task completion; inspect `deploy` notifications (`start`, `success`, `failure`) and logs, and wait with `join_maintenance_thread` when needed. Builds with `RIME_NO_THREADING` execute the tasks synchronously and return their combined result.

Configuration backups are written to `<sync_dir>/<installation_id>/`; core does not automatically merge these YAML backups back into another installation. `UserDictManager::SynchronizeAll` enumerates locally existing user dictionaries. For each name, `Synchronize` merges matching `<dict_name>.userdb.txt` snapshots from installation subdirectories and writes a new local snapshot. A dictionary present only in a remote snapshot is not automatically enumerated as a new local dictionary.

Typical sync directory shape:

```text
RimeSync/
├── installation1/
│   ├── *.yaml                 # optional top-level configuration backups
│   ├── *.txt                  # optional top-level text backups
│   └── <dict_name>.userdb.txt  # user dictionary snapshot
└── installation2/
    └── <dict_name>.userdb.txt
```

## Core Source Checkpoints

| Topic | Source / function |
|-------|-------------------|
| Runtime roots and install destination | `src/rime/setup.cc`: `SetupDeployer`; `src/rime/service.cc`: `CreateResourceResolver`, `CreateDeployedResourceResolver`; `CMakeLists.txt`: `BUILD_DATA` install rule |
| Automatic patch scope | `src/rime/config/auto_patch_config_plugin.cc`: `AutoPatchConfigPlugin::ReviewCompileOutput` |
| Include, patch, replacement, append, and merge | `src/rime/config/config_compiler.cc`: `ParseInclude`, `ParsePatch`, `IncludeReference::Resolve`, `PatchLiteral::Resolve`, `EditNode`, `AppendToList`; `src/rime/config/config_data.cc`: `TraverseCopyOnWrite`, `ResolveListIndex`; `test/config_compiler_test.cc`: `RimeConfigMergeTest` |
| Engine update and candidate ordering | `src/rime/engine.cc`: `ConcreteEngine::ProcessKey`, `OnContextUpdate`, `OnOptionUpdate`; `src/rime/translation.cc`: `Translation::Compare`, `MergedTranslation::Elect` |
| Legacy preset behavior | `src/rime/config/legacy_preset_config_plugin.cc`: `LegacyPresetConfigPlugin::ReviewLinkOutput` |
| Logging API and file selection | `src/rime_api_impl.cc`: `RimeSetup`; `src/rime/setup.cc`: `SetupLogging`; `src/rime/logging.cc`: `CandidateDirectories`, `BuildLogger`, `CreateFileSink`, `RefreshSymlink`, `InitializeLogging` |
| Sync settings and configuration backups | `src/rime/lever/deployment_tasks.cc`: `InstallationUpdate::Run`, `BackupConfigFiles::Run`; `src/rime/deployer.cc`: `Deployer`, `user_data_sync_dir` |
| Sync execution and dictionary snapshots | `src/rime_api_impl.cc`: `RimeSyncUserData`; `src/rime/deployer.cc`: `StartMaintenance`, `Run`; `src/rime/lever/user_dict_manager.cc`: `SynchronizeAll`, `Synchronize`, `Backup`; `src/rime/dict/user_db.cc`: `UserDb::snapshot_extension` |
