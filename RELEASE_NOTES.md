# Preview notes

This page describes the engineering preview. V1.0.0 has not been released. The [Windows x64 preview](https://github.com/Nezarkh007/BeastyRecon/releases/tag/v0.6.0-dev) is available for private testing. Public redistribution is pending review.

**Windows package revision 2** replaces the initial ZIP. It includes the CLI with `report preview` support. Extract it into a fresh folder and keep your existing workspace separate. The application version remains `0.6.0-dev`.

The current application compares offline URL inventory exports by exact hostname. Manual URL additions no longer become historical datasets. Invalid change filters produce an error. Imports record transaction receipts for recovery and reports stream complete exports.

**Limitations:** File imports always create snapshots, even when a file contains a single usable address. Review the source and rejection counts before interpreting differences. Existing legacy attempts cannot be automatically reconciled without a receipt. Retried imports read their source again. Storage is local and unencrypted. This application does not test website availability or security.

See [installation status](INSTALLATION.md), [license](LICENSE) and [change log](CHANGELOG.md).
