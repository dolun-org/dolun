# Third-party software

dolun's own programs are under the dolun License (`LICENSE`), which takes nothing away
from the licenses named here. The ISO also contains the Linux kernel (GPL-2.0-only),
built by dolun from Debian 13's source package with Debian's patches and dolun's
configuration (its complete source goes with each release), and unmodified files from Debian 13
packages, among them the GNU C Library (LGPL-2.1-or-later), BusyBox (GPL-2.0-only),
OpenSSH (BSD-style), OpenSSL (Apache-2.0, also used by `dolun` for HTTPS
and SHA-256), the CA certificate list of ca-certificates (MPL-2.0, joined into
one file at build time, unchanged), e2fsprogs (GPL-2.0, for the
installer) and the GRUB boot loader (GPL-3.0-or-later), which the installer also
puts on the disk.

The boot menu of an installed system uses the 32 pixel bold Terminus Font
(Copyright (c) 2010-2014 Dimitar Toshkov Zhekov, SIL Open Font License 1.1), reduced to the
characters of the menu and converted to GRUB's format at build time. As the license
asks for a changed font, it carries another name, "dolun".

The PDF viewer of the desktop draws letters that a PDF does not bring itself with the
Liberation fonts (Debian package fonts-liberation, SIL Open Font License 1.1), unchanged.

Every ISO carries the complete record in its `/licenses` directory:

- `packages.txt`: each package with its exact version and source package
- `PACKAGE/copyright`: the copyright and license file of each package
- `common-licenses/`: the full license texts those files refer to

## What is in the ISO

The main license of the files that are taken from each package. Many packages have parts under
other free licenses too; `PACKAGE/copyright` in the ISO has all of them, with the names of
their authors, and is what counts.

| Package | What for | License |
|---|---|---|
| linux | the kernel and its modules, built by dolun | GPL-2.0-only, with the syscall note |
| grub-pc-bin, grub-efi-amd64-bin | the boot loader | GPL-3.0-or-later |
| busybox | the shell and basic commands | GPL-2.0-only |
| e2fsprogs | making the data partition | GPL-2.0-only |
| libext2fs2t64 | for e2fsprogs | LGPL-2.0-only |
| libcom-err2 | for e2fsprogs and Kerberos | MIT |
| libblkid1 | for e2fsprogs | LGPL-2.1-or-later |
| libuuid1 | for e2fsprogs | BSD-3-Clause |
| libc6 | the GNU C Library | LGPL-2.1-or-later |
| libgcc-s1, libstdc++6 | the GCC runtime libraries | GPL-3.0-or-later with the GCC Runtime Library Exception 3.1 |
| libcrypt1 | password hashes (libxcrypt) | LGPL-2.1-or-later |
| libssl3t64 | TLS, checksums and signatures (OpenSSL) | Apache-2.0 |
| ca-certificates | the certificates of web servers | MPL-2.0 |
| openssh-server, openssh-client, openssh-sftp-server | SSH | BSD-style and other permissive licenses |
| libgssapi-krb5-2, libkrb5-3, libk5crypto3, libkrb5support0 | for OpenSSH (MIT Kerberos) | MIT and BSD-style |
| libkeyutils1 | for Kerberos | LGPL-2.0-or-later |
| libpam0g | for OpenSSH | BSD-3-Clause or GPL |
| libaudit1 | for OpenSSH | LGPL-2.1 |
| libcap-ng0 | for libaudit1 | LGPL-2.1-or-later |
| libselinux1 | for OpenSSH | public domain |
| libpcre2-8-0 | for libselinux1 | BSD-3-Clause with the PCRE2 exception |
| libwrap0 | for OpenSSH | TCP wrappers license (BSD-style) |
| libwtmpdb0 | for OpenSSH | BSD-2-Clause |
| libsqlite3-0 | for libwtmpdb0 | public domain |
| zlib1g | compression | Zlib |
| libzstd1 | compression | BSD-3-Clause or GPL-2.0-only |
| liblzma5 | compression | 0BSD |
| fonts-liberation | letters of the desktop and of PDFs | OFL-1.1 |
| xfonts-terminus | the font of the boot menu | OFL-1.1 |

This product includes software developed by the University of California, Berkeley and its
contributors, and software developed by Computing Services at Carnegie Mellon University
(http://www.cmu.edu/computing/).

## Libraries that you can replace

`dolun` and `dolun-init` use the GNU C Library and libxcrypt (LGPL-2.1-or-later) as shared
libraries, and you may put your own build of them in their place: dolun checks no signature
of its system when it starts. The system is one file, `boot/system.img` on the ISO and
`dolun/a/system.img` or `dolun/b/system.img` on the boot partition of an installed dolun, a
cpio archive packed with zstd. As root on Linux:

```sh
mkdir system && cd system
zstd -dc ../system.img | cpio -idm
# put the changed library into usr/lib/x86_64-linux-gnu, under the same name
find . | cpio -o -H newc | zstd -19 -o ../system-new.img
```

Then put the new file in the place of the old one, and keep the old one. The next update
brings the libraries of its own version.

## Components

A release also offers these archives, which a machine downloads when its user
chooses them. They are not in the ISO. Each holds its license texts in `licenses`:

- llama.cpp and ggml (MIT), built unmodified, with the code compiled into it that
  its `NOTICE.txt` lists; the GPU part also contains code compiled from the headers
  of NVIDIA CUDA and CCCL.
- NVIDIA's open GPU kernel modules (MIT/GPLv2), built unmodified. The archive's
  `NOTICE` names the source and its SHA-256.

## Sites the browser of the desktop leads to

The browser of the desktop opens https://dolun.org/browser when it starts and when its
Start page button is pressed; it goes elsewhere only to the addresses a person writes or
follows. It has no search engine, and none of another site's code, texts or logos is in it.

## Source code

dolun's own source is not published. For the software by others, each release page offers, next
to the ISO, `dolun-VERSION-third-party-sources.tar`: the complete source packages of every
Debian package named in `packages.txt`, of the boot loader and of the kernel with dolun's
configuration, and the source archive of NVIDIA's open modules, with the scripts and settings
they are built with.

The source of llama.cpp is not in it. Its MIT license does not ask for that, and its repository
also holds documents, pictures, sound and vocabularies of models under terms of their own. The
archive holds the script dolun builds it with, and the address, the commit and the SHA-256 of the
source at its publisher, which is used unchanged.

The packages are taken from a fixed date of the Debian archive, named in `packages.txt`,
so the same source packages are also at that address on
<https://snapshot.debian.org>.

## The model catalog

`catalog/catalog.tsv`, also in the ISO, contains quality scores from Epoch AI,
"Epoch Capabilities Index", https://epoch.ai/eci, licensed under Creative Commons
Attribution 4.0 (https://creativecommons.org/licenses/by/4.0/). Only some rows are
taken; the scores are not changed.

Model, organization and GPU names in the catalog are trademarks of their owners.
dolun is not affiliated with or endorsed by them, nor by Hugging Face, from
whose site each machine downloads models. The search on the Models page is Hugging
Face's public interface (https://huggingface.co/docs/hub/api), asked by each machine
without an account when a person searches, under
https://huggingface.co/terms-of-service. No code, logo or list of theirs is in dolun,
apart from the facts about single models in the catalog.

`catalog/licenses.tsv`, also in the ISO, is dolun's own short summary of what
common model licenses ask, written from their texts, each with a link to the
full text; the summary does not replace the license. The texts themselves are not in dolun,
apart from the common ones of Debian: a machine reads them from their owners' pages when a
person is about to accept one.

## Time zones

The list of time zones is made from the time zone database, which is in the public
domain, and the names of the countries in four languages from Unicode CLDR (Copyright (c)
Unicode, Inc., Unicode License v3; the text is in the ISO as `licenses/unicode-cldr`).

## Names of letters in PDFs

The PDF viewer is dolun's own. The names that PDF files give to letters, such as "Aacute", are
those of the Adobe Glyph List (https://github.com/adobe-type-tools/agl-aglfn), of which `dolun`
holds a part in a form of its own, under this license:

Copyright 2002-2019 Adobe (http://www.adobe.com/).

Redistribution and use in source and binary forms, with or without modification, are permitted
provided that the following conditions are met:

Redistributions of source code must retain the above copyright notice, this list of conditions
and the following disclaimer.

Redistributions in binary form must reproduce the above copyright notice, this list of
conditions and the following disclaimer in the documentation and/or other materials provided
with the distribution.

Neither the name of Adobe nor the names of its contributors may be used to endorse or promote
products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR
IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND
FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR
CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER
IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT
OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Scientific data

dolun contains no scientific data. Each machine downloads them itself, when a person asks,
from the public services of PubMed Central and NCBI (E-utilities and the PMC article datasets),
UniProt, the Gene Ontology, HGNC and Reactome; dolun shows the address and the terms of
each. The license and the source are kept beside the data. These names are used only to say
where the data come from; dolun is not affiliated with or endorsed by any of them. NCBI's
copyright notice and disclaimer: https://www.ncbi.nlm.nih.gov/home/about/policies/

## Trademarks

Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries.
Debian is a registered trademark owned by Software in the Public Interest, Inc. dolun is based on Debian and is not an official Debian product.
NVIDIA and CUDA are trademarks and/or registered trademarks of NVIDIA Corporation in the U.S. and other countries.
Hugging Face is a trademark of Hugging Face, Inc.
Adobe is a trademark of Adobe Inc.
The names of models, organizations and GPUs are trademarks of their owners.
None of them is affiliated with dolun or endorses it.

## Not included

The ISO contains no NVIDIA software, no inference engine, no firmware and no models.
NVIDIA's driver and CUDA libraries are fetched by each machine from NVIDIA, when the
person accepts NVIDIA's licenses; dolun does not redistribute them. Models are
downloaded by each machine from their own pages on Hugging Face, when the
person asks and accepts the model's license; dolun does not redistribute them. When the NVIDIA
driver is installed on a machine, `dolun` runs its `nvidia-smi` program to read
graphics memory use; it is not linked with any NVIDIA library.
