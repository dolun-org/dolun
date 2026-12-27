<p align="center">
  <img src="images/cover.png" width="100%" alt="dolun: your home bio lab AI server">
</p>

<p align="center">
  <b><a href="https://github.com/dolun-org/dolun/releases/latest">Download</a></b> ·
  <a href="https://dolun.org/docs.html">Documentation</a> ·
  <a href="releases/27.0.md">What is in 27.0</a> ·
  <a href="https://dolun.org">dolun.org</a>
</p>

dolun is a whole operating system for one job: running language models on your own PC, made
with the life sciences in mind. Write one image of about 30 MB to a USB stick, start the PC
from it, and install dolun on a disk of its own. Your questions, your files and the answers
stay on that machine. It is free of charge, at home, at school and at work.

<p align="center">
  <img src="images/desktop.webp" width="100%" alt="The dolun desktop, with a pipeline that runs every Monday">
</p>

## What it does

- **Chat** with models that run on your graphics card, or small ones on the processor.
  Conversations stay on the disk, to search and go on with.
- **Models that fit.** dolun works out what your card holds, shows the license of a model
  before the download, and checks what it downloaded.
- **Pipelines.** Models one after the other, with steps that search the library, read and write
  files or check a text; once, in rounds, or every Monday at nine.
- **A scientific library.** Open articles, genes, proteins and pathways from PubMed Central,
  NCBI, UniProt and others, which a model can search and read.
- **Where you are.** On the machine's own screen, over SSH, in the browser of another computer,
  or on a small desktop. Your own programs use the standard chat completions API.
- **A desktop of its own.** Windows, menu, text editor, PDF viewer, terminal and a simple
  browser, written from scratch in C. No GNOME or KDE underneath and no ready-made browser
  engine, and it takes no graphics memory from the model. An experiment, off until you turn it on.
- **No telemetry.** No account, and nothing about you is sent to us or to anyone.
- **Updates in place**, signed, and taken back by themselves if they do not come up.

<p align="center">
  <img src="images/tui.webp" width="100%" alt="The text screen of dolun: the Settings page">
</p>

## What it needs

| | |
|---|---|
| Processor | 64 bit x86, Intel or AMD |
| Memory | 1 GB for dolun; a model on the processor needs about its file size on top |
| Graphics | optional: NVIDIA, Turing (GTX 16, RTX 20) or newer |
| Firmware | UEFI, with Secure Boot turned off |
| Disk | a whole disk: 4 GB for dolun, 1.5 GB for the driver, and your models |
| Network | wired Ethernet with DHCP |

Not in 27.0: Wi-Fi, Secure Boot, models on AMD and Intel cards, one model over several cards.

## Under the hood

dolun is a Linux distribution based on **Debian 13**. It is not Debian with programs added on
top: only the parts that a model server needs are taken from it, as they are, and the rest is
dolun's own.

| | |
|---|---|
| Base | Debian 13, from one fixed day of its archive. 35 packages, unchanged; no `apt` and no package manager on the machine |
| Kernel | Linux 6.12.122 from Debian's source with Debian's patches and none of ours, built by dolun with its own configuration (`6.12.122-dolun1`) |
| First program (PID 1) | dolun's own, written in C. No systemd and no udev |
| Screens | the text screen, the desktop and the browser page are dolun's own. No X, no Wayland, no display manager, so graphics memory stays free for the model |
| Libraries and tools | the GNU C Library, OpenSSL, OpenSSH, BusyBox, e2fsprogs, all from Debian |
| Boot loader | GRUB 2.12, from Debian |
| Engine | llama.cpp 1.2.0, built from the unchanged source; downloaded when you choose it |
| GPU | NVIDIA driver 620.73.04 with its open kernel modules, and CUDA 13.5; downloaded when you accept NVIDIA's licenses |
| Disk | GPT, a 512 MB boot partition and one ext4 partition for your data. The system runs from memory |

**What is different in the kernel.** The drivers of the disks dolun starts from (NVMe, SATA,
USB, ext4, FAT) are built in. What a model server never uses is left out: cameras and TV cards,
old buses, hosting virtual machines, unused file systems. Drivers for AMD and Intel graphics,
Wi-Fi and Bluetooth are still built, for later versions. A model does not answer faster because of
the kernel, and we do not claim it does; it makes dolun smaller and gives less to attack.

**Security updates.** When Debian fixes the kernel or a library, dolun builds the image again
from a newer day of Debian's archive, and it reaches you as a signed update. The system has two
places on the disk: the new version starts once on trial, and if it does not come up, the next
start is the old one again. Updates 27.1 to 27.4 come one each quarter,
and dolun 27 is looked after through December 31, 2027.

**Firmware.** The image carries none. Some network cards want it and work with fewer features
without it.

The [documentation](https://dolun.org/docs.html#kernel) says more about each of these.

## Install

1. [Download](https://github.com/dolun-org/dolun/releases/latest) the file that ends in
   `.iso`, and check it (below).
2. Write it to a USB stick. Everything on the stick is erased.
3. Start the PC from the stick, with a network cable in. Nothing changes until you confirm.
4. Open Install, and choose the disk, your name and password and the components.

**Installing erases the chosen disk.** Other disks are only read. The
[documentation](https://dolun.org/docs.html) goes through every step.

## Check what you downloaded

Take dolun only from the releases of this repository. Each has a file `SHA256SUMS`:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

Updates are signed. An installed dolun takes none that is not.

## Where is the source?

dolun's own source code is not published, and this repository does not hold it. The source of
the software by others that comes with dolun, such as the Linux kernel, GRUB, BusyBox and the
Debian packages, is on every release page: `dolun-VERSION-third-party-sources.tar`.

## Questions, bugs, ideas

Open an [issue](https://github.com/dolun-org/dolun/issues) or write to dolun-org@proton.me.
For security flaws see [SECURITY.md](SECURITY.md).

## Citing dolun

If dolun helped with an article, a thesis or another work, we would be glad if you cite it. You
do not have to.

> dolun, version 27.0 (2026). https://dolun.org

## License

dolun is free to use for any purpose and may be passed on unchanged and free of charge, under
the [dolun License](LICENSE). It may not be sold, also not as a paid installation or on a
machine for sale, or given out in a changed form. Software by others in it keeps its own
license: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Disclaimer

dolun comes without any warranty, and you use it at your own risk. Models make mistakes: check what
matters. dolun is not a medical device. AI tools helped in making it. The full text is in
[DISCLAIMER.md](DISCLAIMER.md).

**Legal concerns**, such as a question about copyright or a trademark: please write to
dolun-org@proton.me. We look at every message, and correct or remove what is not right.

## Names of others

dolun is based on Debian. It is not affiliated with or endorsed by the Debian project.
Debian is a registered trademark owned by Software in the Public Interest, Inc.
Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries.
NVIDIA and CUDA are trademarks and/or registered trademarks of NVIDIA Corporation in the U.S. and other countries.
Hugging Face is a trademark of Hugging Face, Inc.
The names of other projects, models and companies are trademarks of their owners, who have
nothing to do with dolun.
