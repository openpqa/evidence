# OpenPQA evidence

Supporting and provenance material for the OpenPQA manifesto: copies of the documents behind statements on [openpqa.org](https://openpqa.org/) that the site does not link directly.

The site describes a pattern across an industry and names no maker of hardware. Where a statement rests on a maker’s own document, the site marks it with an asterisk and gives a number. This repository holds that document under the same number, so that a reader can check the statement in one click.

The manifesto is revised, and its evidence with it. Each revision of the manifesto has its own folder here, complete in itself, with the number the manifesto prints in its title block:

- [manifesto/revision-2](manifesto/revision-2/): revision 2, launched 11 December 2026. [Ledger](manifesto/revision-2/LEDGER.md).

A folder is not changed once its revision is published. A later revision gets a new folder, so what any past revision rested on stays readable. Each ledger lists every document, what it is, the date it carries, the date we fetched it, and its checksum.

## Notice

- Each file is a copy of a document that its owner published at a public address. We fetched it without a login, a registration or a payment.
- Copyright in every document stays with its owner. We claim none. The copies are kept as a dated record of what we read, so that our statements can be checked, and for no other use.
- Files are stored unchanged and named by number. Our own text here names no maker, so that these copies do not compete in search results with the owners’ own. The owner’s copy is the authoritative one, and each document says whose it is.
- If you own a document here and want it removed, write to contact@openpqa.org. We will remove it from every revision and leave its ledger lines in place, marked as removed.

The rules we follow for adding a document are in [PUBLISHING.md](PUBLISHING.md).

## Checking the copies

Run these inside a revision’s folder. The files match the ledger:

    shasum -a 256 -c SHA256SUMS

The checksum list and the ledger were signed by OpenPQA:

    ssh-keygen -Y verify -f ../../allowed_signers -I admin@openpqa.org -n openpqa-evidence -s SHA256SUMS.sig < SHA256SUMS
    ssh-keygen -Y verify -f ../../allowed_signers -I admin@openpqa.org -n openpqa-evidence -s LEDGER.md.sig < LEDGER.md

The checksum list existed at the time two independent authorities say it did:

    openssl ts -reply -in SHA256SUMS.digicert.tsr -text
    openssl ts -reply -in SHA256SUMS.sectigo.tsr -text

To verify a timestamp fully, add the authority’s root certificate: `openssl ts -verify -data SHA256SUMS -in SHA256SUMS.digicert.tsr -CAfile <root>`.

`admin@openpqa.org` in those commands is the name the key signs under, not the address to write to. The signing key is an elliptic-curve key, because that is what common tools verify today. The dates do not depend on it: they rest on the timestamps.
