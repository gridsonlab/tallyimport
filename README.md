# AccountGST Import

AccountGST Import synchronizes vouchers and opening balances from AccountGST into TallyPrime.

## Download and install

The first public release is planned as **3.0**. The [latest release](https://github.com/gridsonlab/tallyimport/releases/latest) shows the current released version and its downloads once available.

1. Download `AccountGSTImport.tcp` from the release assets. Compare its SHA-256 with the release notes.
2. Save the file in a Windows folder you can access. In TallyPrime, open **F1 Help → TDLs & Add-ons → F4 Manage Local TDLs** and enable the file for loading on startup.
3. Open **AccountGST** from the Gateway and configure the selected company.

The package is one TCP. The product has been tested on TallyPrime 7.2. Check the release notes for the scope verified for each release.

## Update or roll back

Choose **AccountGST → Update Latest Version**. When a newer release is available, TallyPrime can open the release page in your browser. Close TallyPrime, back up your existing TCP, and replace the file at its current path while keeping the name `AccountGSTImport.tcp`. Restart TallyPrime and check the version. To roll back, close TallyPrime and restore the backup to that same path.
