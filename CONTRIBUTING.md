# Contributing to tuya-local

Thanks for taking the time to help out. Thoughtful bugs reports, translation improvements, code changes and unique device configuration submissions all help to make this integration better.

Target repository: [make-all/tuya-local](https://github.com/make-all/tuya-local)

Branches:
  main: where releases are made from
  community: community reviewed PRs for device configs will be auto-merged here
    - enable pre-releases in Marketplace to install this version (configs may be subject to incompatible changes before merging to main)


## Reporting issues

- Please search existing issues first to avoid duplicate reports.
- There are three issue templates defined for this project, please use the appropriate one when filing a new request.
- All issues reported to the project must be human-in-loop, reported using the templates set up for the project.
- Please keep descriptions concise and easy to understand. An AI created essay may be complete and "well-reasoned", but is often difficult to follow and comes across as unnecessary argumentative.
- Any issues submitted directly through the API by agents will be instantly closed without further explanation.

## Development setup

1. Fork this repository and clone your fork.
2. Install Python 3.14 and uv (on Linux, or in WSL or a Linux VM is best due to HA dependencies)
3. Create a feature branch for each item that you want to work on.
4. Ensure your code is formatted consistently with `uv run ruff format` and `uv run ruff check --select I`


## Testing your changes

Run unit tests with `uv run pytest` or other checks with `uv run ruff check`
- If your change is to translations only, `uv run pytest tests/test_translations.py` is quicker than the full tests.
- If your change is to yaml device configs only, `uv run pytest tests/test_device_config.py` is quicker than the full tests.
- If you made changes to python code, please update or write new unit tests for the changed code.
  Currently coverage is lacking due to removal of device specific tests (which do not scale), which
  used to exercise most of the Python code, but restoration of entity level instead of device
  level tests is needed to bring coverage back to near full.


## Pull requests

Please keep pull requests focused on a single change. Use the PR description to briefly explain what the change does and why it is needed. PRs should resolve an issue that has already been filed for the project. If you are submitting a new device config, or fixing a minor bug then please feel free to submit your PR immediately. If you are submitting a new feature, please allow maintainers to respond in the issue first, as your approach may differ from the direction the maintainers want to take the project.

Some guidelines to help the process go smoothly:

- Do not submit changes to DEVICES.md or ACKNOWLEDGEMENTS.md along with your changes, as changes to these files have a high probability of merge conflict, which will delay your PR.

- Do not combine device config changes with translation changes without prior discussion about the new translation keys. In general it is better to submit the config changes using existing translations, and follow-up with a separate PR to add the missing translations.

- Do not submit new translation strings for just one or two languages. This is placing a burden on other maintainers to finish the job.

- By submitting your work to this project, you are making it available to a wider audience than just yourself. This requires a higher standard than "works for me", so please do not be surprised if you are asked questions or requested to change some aspects of your contribution.

- Please understand that the maintainers' time is finite, and if they make a judgement to quickly make changes to your PR before merging it, rather than requesting the changes to be made by you, it is with good intentions to save time, not because they do not appreciate what you have done.

- Due to high volume of AI generated pull requests, it is frequently necessary to put a hold on PRs to allow maintainers time to review what is already in the queue. Please **do not try to work around this** by making your PR an issue, or a discussion, as this is just effectively a DoS attack on those communicaiton channels for other users who are using them for their intended purpose.

# Finding information for issue reporting

## Logs

The logs requested are generally output at WARNING level so you do not need to adjust any log settings from the defaults to capture the logs. For some bug reports, more detailed DEBUG logs may be required. Please review logs before attaching to ensure that no sensitive information is accidentally disclosed in the log messages for this and other integrations.

## Diagnostics

For some types of issue, the device diagnostics are more useful than log messages. Diagnostics is more like a snapshot of the current accumulated state of entities and the cached Tuya protocol info, while logs are events that happen at specific times. Diagnostics have the advantage that HA provides a redaction method to avoid sensitive information disclosure, though this may not always work - config files may be missing the marking of sensitive fields, or if the config file is not matching the device perfectly, sensitive info may get through. So please still review before sending.

## DPS information

DPS information is important for understanding how a device functions. Even if you are submitting a new config yourself, the maintainers need to review it, and judge future changes that other users may submit, so it is better if they have this information available in as high quality as possible.

### Query Things Data Model

This is the preferred information, as it is usually complete and accurate for most devices. It does require a Tuya Developer logon however. The format is not easily human readable (single line JSON embedded inside JSON), and descriptions are often in Chinese, but original format is preferred so the maintainers can reformat it themselves. The Tuya Developer portal is reorganized frequently, current location is under "Cloud" -> "API Explorer" -> "Device Control" 

### Other sources

Other sources generally miss some dps completely and often describe the cloud protocol, which can differ slightly from the local protocol, especially for enums and values that are described as "json" in cloud protocol. But some are available with normal user authentication to Tuya's cloud, such as used by HA's built in Tuya integration, so can be used as a last resort.

Important information is:

- The numeric dp id (missing from device specification API call, present on device details)
- The name of the dp (generally present in cloud specifications)
- The range of integer and enum values (missing from device details, present on device specification)
- Whether the value is read-only, read-write, or write-only (often provided indirectly by splitting the result into "functions" and "status" sections, write-only dps are generally missing from cloud descriptors)
- Documentation on the format of raw binary fields (usually missing from cloud docs, even Query Things Data Model is hit and miss for this).

If you are using a source that is not Query Things Data Model, please provide as much of the above as possible, the first three are a minimum. You may need to use more than one source, or do some of your own investigation to get the minimum needed info.

Do not blindly trust that your AI agent has gotten the full information it needed. AI is designed to be a people pleaser and will silently fill any gaps in its modelling of the problem you give it with hallucinations originating elsewhere.
