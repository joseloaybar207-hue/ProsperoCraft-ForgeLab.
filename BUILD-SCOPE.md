# Independent Forge 1.20.1 research: first cloud target-image build

This repository is a user-owned experimental build lab, not the official
ProsperoCraft project. It does not contain or distribute Minecraft, mods,
account data, keys, game files, console logs, installed console firmware or
device identifiers. It does not install anything on the PS5.

Upstream: https://github.com/mateo-cogeanu/ps5-java25-homebrew/tree/bc5c1e21ce8285e96a4ef160f38726cc50150d06

The first workflow uses a free public-repository macOS ARM runner and
reproduces the upstream isolated Java 17 build with a minimal opt-in naming
module patch. It also explicitly includes jdk.unsupported and jdk.zipfs
for the real Forge bootstrap and archive-reader requirements verified in
prior host experiments. Compilation is reduced from four to two jobs for
runner RAM. The LLVM 22 toolchain is installed from Homebrew, which may
provide a later patch release than the upstream documented 22.1.7; the
actual version is printed, so results are experimental rather than a claim
of bit-identical reproduction. The PS5 SDK archive and upstream source
commits remain hash/revision pinned by the workflow and upstream tools.

The workflow only builds and audits the target Java17 core and class-only
image. No game launch, title package, or PS5 runtime acceptance is claimed.
Only diagnostic logs and metadata are retained as Actions artifacts.
The next step after a successful target build is a distinct standalone,
no-game archive probe with a separately verified unused title identity.

The public upstream licenses and attribution remain intact; the original
small module-selection patch is GPL-3.0-or-later. No changes are pushed to
the upstream maintainer's repository.
