# StampaFattureSDI

A bash script to convert Italian's SDI electronic invoices to PDF documents.

`StampaFattureSDI` uses a XSLT style sheet to print documents. You **DO MUST** manually download this style sheet and make it available to the script. At the time of writing, the latest version is [this one](https://www.assosoftware.it/wp-content/uploads/2025/03/FoglioStileAssoSoftware.zip). Download it and unzip somewhere (the script defaults to `.StampaFattureSDI/FoglioStileAssoSoftware.xsl` in your home directory).

## LICENSE

Copyright Ugo Paternostro 2026. Licensed under the EUPL-1.2 or later.

See [LICENSE](LICENSE.md) for license full text, or visit [European Commission Joinup site](https://joinup.ec.europa.eu/collection/eupl) for latest version.

## USAGE

`StampaFattureSDI` can be used as a filter, reading an invoice from `stdin` and writing PDF file to `stdout`, or as a batch converter, supplying invoices names as arguments.

In this second case, output files are named from input names substituting `.xml.p7m` extension with `.pdf` one.

### Installation

Clone the repository somewhere:

    git clone https://github.com/upaternostro/StampaFattureSDI.git

create a link to the script in the `PATH`:

    ln StampaFattureSDI/StampaFattureSDI ~/bin

### Requirements

`StampaFattureSDI` requires `openssl`, `xsltproc` and `wkhtmltopdf`.

Under Fedora, `openssl` is normally already installed, `xsltproc` is provided by `libxslt` and `wkhtmltopdf` has its own package, so

    sudo dnf install openssl xsltproc wkhtmltopdf

will install all the requirements, if missing.

### Switches, options and parameters

`StampaFattureSDI` accepts the following options, both in short or long form:

* `-h` or `--help`: prints help and exits;
* `-c` or `--create`: create destination directory if not existant;
* `-d` or `--debug`: add debug output;
* `-o` or `--output`: sets output directory (default: current dir);
* `-q` or `--quiet`: suppress informational messages;
* `-s` or `--style`: sets stylesheet (default: `.StampaFattureSDI/FoglioStileAssoSoftware.xsl` in your home directory).

Remaider parameters are treated as invoice file names. If no file names are provided, `StampaFattureSDI` switches to filter mode reading the invoice from `stdin` and writing the PDF to `stdout`. One exception to parameters treated as file names is the `-` value: this can be used to force reading from `stdin`. Please note that the `-` is incompatible with other file names (i.e.: it must be the only input).

## EXAMPLES

### Filter mode

    StampaFattureSDI < invoice_file.xml.p7m > invoice_file.pdf

### Batch mode

    StampaFattureSDI *.xml.p7m
