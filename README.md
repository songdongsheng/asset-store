# asset-store
Early Stage Program

## [GCC](https://gcc.gnu.org/)
<!--
$ git commit -avm "$(git -c log.showSignature=false log -1 --format=format:%B)"

git log --show-signature
git log --pretty=format:"%h %an %ad %s %G?"
git tag --contains HEAD | sort -V | tee 1
git diff --ignore-cr-at-eol --word-diff --word-diff-regex="[^[:space:],-._]+"
git diff --ignore-cr-at-eol --word-diff --word-diff-regex="[[:alnum:]]+|[^[:space:]]"
📁(U+1F4C1)🔄🔃🌀⏳✅⚠️🐛🐞🪲❌⛔🧪
For non **$(uname -m)-linux-gnu** packages, they are **cross-compilation** tools running on the **$(uname -m)-linux-gnu** host, not native programs!
        ln -s gcc-12.5.0-20250711-riscv64-linux-gnu.2.28.tar.xz     gcc-12.5.0-riscv64-linux-gnu.tar.xz
        ln -s gcc-13.5.0-20260911-riscv64-linux-gnu.2.28.tar.xz     gcc-13.5.0-riscv64-linux-gnu.tar.xz
        ln -s gcc-14.4.0-20260626-riscv64-linux-gnu.2.28.tar.xz     gcc-14.4.0-riscv64-linux-gnu.tar.xz
        ln -s gcc-15.3.0-20260612-riscv64-linux-gnu.2.31.tar.xz     gcc-15.3.0-riscv64-linux-gnu.tar.xz
        ln -s gcc-16.2.0-20260807-riscv64-linux-gnu.2.31.tar.xz     gcc-16.2.0-riscv64-linux-gnu.tar.xz

        ln -s gcc-16.2.1-20260830-aarch64-linux-gnu.2.17.tar.xz     gcc-16.2.1-aarch64-linux-gnu.tar.xz
        ln -s gcc-16.2.1-20260830-riscv64-linux-gnu.2.31.tar.xz     gcc-16.2.1-riscv64-linux-gnu.tar.xz
        ln -s gcc-16.2.1-20260830-x86_64-linux-gnu.2.17.tar.xz      gcc-16.2.1-x86_64-linux-gnu.tar.xz

gh release create clang+llvm-22.1.8 --repo songdongsheng/asset-store --title "Clang + LLVM 22.1.8" --notes "Build from Clang + LLVM 22.1.8 (20260616)" --latest=false

git tag | sort -V | python3 -c "
import sys, re
from collections import defaultdict

groups = defaultdict(list)
others = []

for line in sys.stdin:
    line = line.rstrip()
    if not line: continue
    if re.search(r'-\d{8}$', line):
        tag, date = line.rsplit('-', 1)
        groups[tag].append((date, line))
    else:
        others.append(line)

# for line in others:
#     print(line)

for entries in groups.values():
    if len(entries) > 3:
        entries.sort(key=lambda x: x[0], reverse=True)
        for _, line in entries[3:]:
            print(line)
"

while read tagName rest; do
    gh release delete "${tagName}" --yes --cleanup-tag --repo songdongsheng/asset-store
done << EOF
    loongarch64-linux-gnu.2.38-anolis-23.4-20260510
    loongarch64-linux-gnu.2.38-tencentos-4.6-20260515
    loongarch64-linux-gnu.2.42-20260527
    riscv64-linux-gnu.2.41-20260515
    riscv64-linux-gnu.2.42-20260515
EOF

git fetch --tags --prune --prune-tags --force --no-deepen origin

net use O: /delete
net use P: \\rpi3bp-01.local\pi       /USER:rpi3bp-01.local\pi       /PERSISTENT:YES
net use R: \\rv2-01.local\dongsheng   /USER:rv2-01.local\dongsheng   /PERSISTENT:YES
net use O: \\opi4p-01.local\dongsheng /USER:opi4p-01.local\dongsheng /PERSISTENT:YES
-->
- Under Development
  - [GCC](https://gcc.gnu.org/gcc-17/changes.html) - [17.x](https://github.com/gcc-mirror/gcc/commits/maste) - [20261212](http://github.com/gcc-mirror/gcc/commit/1e691198837cc654c6642fc85a6e8e1025836ad3) : (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-17.0.0-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-17.0.0-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-17.0.0-x86_64-linux-gnu))-linux-gnu**
- Supported Releases
  - [GCC](https://gcc.gnu.org/gcc-16/changes.html) - [16.x](https://github.com/gcc-mirror/gcc/commits/releases/gcc-16) - [20261211](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=f08bd5876787c3b2d84c03df15a1898b551f2763): (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-16.2.1-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-16.2.1-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-16.2.1-x86_64-linux-gnu))-linux-gnu**
  - [GCC](https://gcc.gnu.org/gcc-15/changes.html) - [15.x](https://github.com/gcc-mirror/gcc/commits/releases/gcc-15) - [20261211](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=f2ab6e819944c7ae9133d1f3e52cd17c8678c206s): (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-15.3.1-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-15.3.1-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-15.3.1-x86_64-linux-gnu))-linux-gnu**
  - [GCC](https://gcc.gnu.org/gcc-14/changes.html) - [14.x](https://github.com/gcc-mirror/gcc/commits/releases/gcc-14) - [20261211](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=a974b9ee409898325521f66efddae2df759a92e8): (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-14.4.1-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-14.4.1-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-14.4.1-x86_64-linux-gnu))-linux-gnu**
- Archived Releases
  - [GCC](https://gcc.gnu.org/gcc-16/changes.html) - [16.2.0](https://gcc.gnu.org/onlinedocs/16.2.0/) - [20260807](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=78d4ac73dd391005b895a6148cd9831e28e1208b): (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-16.2.0-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-16.2.0-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-16.2.0-x86_64-linux-gnu))-linux-gnu**
  - [GCC](https://gcc.gnu.org/gcc-15/changes.html) - [15.3.0](https://gcc.gnu.org/onlinedocs/15.3.0/) - [20260612](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=4db0e8df15bef836558857c291c323add11d035c): (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-15.3.0-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-15.3.0-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-15.3.0-x86_64-linux-gnu))-linux-gnu**
  - [GCC](https://gcc.gnu.org/gcc-14/changes.html) - [14.4.0](https://gcc.gnu.org/onlinedocs/14.4.0/) - [20260626](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=8a6e2f71484abbf0d14c6db8e672576fad7492c8): (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-14.4.0-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-14.4.0-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-14.4.0-x86_64-linux-gnu))-linux-gnu**
  - [GCC](https://gcc.gnu.org/gcc-13/changes.html) - [13.5.0](https://gcc.gnu.org/onlinedocs/13.5.0/) - [20260911](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=0bba35ae26a574150f6d1ae55f8ab1f4c2314a56): (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-13.5.0-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-13.5.0-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-13.5.0-x86_64-linux-gnu))-linux-gnu**
  - [GCC](https://gcc.gnu.org/gcc-12/changes.html) - [12.5.0](https://gcc.gnu.org/onlinedocs/12.5.0/) - [20250711](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=c17d40bb3778bca5e81595f033df9222b66658eb): (**[✅aarch64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-12.5.0-aarch64-linux-gnu)|[✅riscv64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-12.5.0-riscv64-linux-gnu)|[✅x86_64](https://github.com/songdongsheng/asset-store/releases/tag/gcc-12.5.0-x86_64-linux-gnu))-linux-gnu**

## [Clang + LLVM](https://llvm.org/)
<!--
2025-07-08 23:06:32 (1752015992) -> 2025-12-12 10:35:47 (1765535747) -> 2026-06-16 13:46:35 (1781617595)
20.1.8-20250708-g87f0227cb       -> 21.1.8-20251212-g2078da43e       -> 22.1.8-20260616-gca7933e47
-->
- [Clang](https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html) + [LLVM](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html) - [23.x](https://github.com/llvm/llvm-project/commits/release/23.x)
    - [Clang + LLVM 23.1.8 - 20261215](https://github.com/llvm/llvm-project/releases/tag/llvmorg-23.1.8): [(✅aarch64|✅riscv64|✅x86_64)-linux-gnu and ✅Windows 10+](https://github.com/songdongsheng/asset-store/releases/tag/clang+llvm-23.1.8)
    - [Clang + LLVM 23.1.7 - 20261201](https://github.com/llvm/llvm-project/releases/tag/llvmorg-23.1.7): [(✅aarch64|✅riscv64|✅x86_64)-linux-gnu and ✅Windows 10+](https://github.com/songdongsheng/asset-store/releases/tag/clang+llvm-23.1.7)
    - [Clang + LLVM 23.1.6 - 20261117](https://github.com/llvm/llvm-project/releases/tag/llvmorg-23.1.6): [(✅aarch64|✅riscv64|✅x86_64)-linux-gnu and ✅Windows 10+](https://github.com/songdongsheng/asset-store/releases/tag/clang+llvm-23.1.6)
- Archived Releases
    - [Clang](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html) + [LLVM](https://releases.llvm.org/22.1.0/docs/ReleaseNotes.html) - [22.1.8 - 20260616](https://github.com/llvm/llvm-project/releases/tag/llvmorg-22.1.8): [(✅aarch64|✅riscv64|✅x86_64)-linux-gnu and ✅Windows 10+](https://github.com/songdongsheng/asset-store/releases/tag/clang+llvm-22.1.8)
    - [Clang](https://releases.llvm.org/21.1.0/tools/clang/docs/ReleaseNotes.html) + [LLVM](https://releases.llvm.org/21.1.0/docs/ReleaseNotes.html) - [21.1.8 - 20251216](https://github.com/llvm/llvm-project/releases/tag/llvmorg-21.1.8): [(✅aarch64|✅riscv64|✅x86_64)-linux-gnu and ✅Windows 10+](https://github.com/songdongsheng/asset-store/releases/tag/clang+llvm-21.1.8)
    - [Clang](https://releases.llvm.org/20.1.0/tools/clang/docs/ReleaseNotes.html) + [LLVM](https://releases.llvm.org/20.1.0/docs/ReleaseNotes.html) - [20.1.8 - 20250708](https://github.com/llvm/llvm-project/releases/tag/llvmorg-20.1.8): [(✅aarch64|✅riscv64|✅x86_64)-linux-gnu and ✅Windows 10+](https://github.com/songdongsheng/asset-store/releases/tag/clang+llvm-20.1.8)

## [GnuPG](https://gnupg.org/download/index.html)
- [GnuPG 2.5](https://github.com/gpg/gnupg/blob/master/NEWS)
    - [GnuPG 2.5.25 - 20261209](https://gnupg.org/ftp/gcrypt/gnupg/gnupg-2.5.25.tar.bz2): [(aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/GnuPG-2.5.25)
    - [GnuPG 2.5.24 - 20260923](https://gnupg.org/ftp/gcrypt/gnupg/gnupg-2.5.24.tar.bz2): [(aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/GnuPG-2.5.24)
    - [GnuPG 2.5.22 - 20260831](https://gnupg.org/ftp/gcrypt/gnupg/gnupg-2.5.22.tar.bz2): [(aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/GnuPG-2.5.22)
- [GnuPG 2.2 - ELTS](https://github.com/gpg/gnupg/blob/STABLE-BRANCH-2-2/NEWS)
    - [GnuPG 2.2.57 - 20261120](https://github.com/songdongsheng/asset-store/releases/download/GnuPG-2.2.57/gnupg-2.2.57.tar.xz): [(aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/GnuPG-2.2.57)
    - [GnuPG 2.2.56 - 20260910](https://github.com/songdongsheng/asset-store/releases/download/GnuPG-2.2.56/gnupg-2.2.56.tar.xz): [(aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/GnuPG-2.2.56)
    - [GnuPG 2.2.55 - 20260827](https://github.com/songdongsheng/asset-store/releases/download/GnuPG-2.2.55/gnupg-2.2.55.tar.xz): [(aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/GnuPG-2.2.55)

## [Podman, Buildah and Skopeo](https://github.com/containers/)
- [Say "Hello" to Buildah, Podman, and Skopeo](https://www.redhat.com/en/blog/say-hello-buildah-podman-and-skopeo)
- [Characteristics of Podman, Buildah, and Skopeo](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/deploy-characteristics_of_podman_buildah_and_skopeo)
- [Running Skopeo, Buildah, and Podman in a container](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/deploy-running_skopeo_buildah_and_podman_in_a_container)
- [Manage containerized applications and pods](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/deploy-manage_containerized_applications_and_pods)
- [20261124 (aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/buildah-podman-skopeo-20261124) - [Buildah](https://github.com/containers/buildah/releases) 1.46.1, [Podman](https://github.com/containers/podman/releases) **6.2.1**, and [Skopeo](https://github.com/containers/skopeo/releases) 1.25.2
- [20261116 (aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/buildah-podman-skopeo-20261116) - [Buildah](https://github.com/containers/buildah/releases) **1.46.1**, [Podman](https://github.com/containers/podman/releases) **6.2.0**, and [Skopeo](https://github.com/containers/skopeo/releases) **1.25.2**
- [20261012 (aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/buildah-podman-skopeo-20261012) - [Buildah](https://github.com/containers/buildah/releases) **1.45.2**, [Podman](https://github.com/containers/podman/releases) **6.1.4**, and [Skopeo](https://github.com/containers/skopeo/releases) 1.24.1
- [20260915 (aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/buildah-podman-skopeo-20260915) - [Buildah](https://github.com/containers/buildah/releases) **1.45.1**, [Podman](https://github.com/containers/podman/releases) **6.1.2**, and [Skopeo](https://github.com/containers/skopeo/releases) **1.24.1**
- [20260902 (aarch64|riscv64|x86_64)-linux-gnu](https://github.com/songdongsheng/asset-store/releases/tag/buildah-podman-skopeo-20260902) - [Buildah](https://github.com/containers/buildah/releases) 1.45.0, [Podman](https://github.com/containers/podman/releases) **6.1.1**, and [Skopeo](https://github.com/containers/skopeo/releases) 1.24.0

## Linux emulation & containers
- [QEMU user mode emulation](https://hub.docker.com/r/songdongsheng/qemu-user-static/tags), built from debian testing package [qemu-user](https://packages.debian.org/sid/qemu-user)
- QEMU system mode emulation for [aarch64-linux](https://github.com/songdongsheng/asset-store/releases/tag/qemu-aarch64-linux), [riscv64-linux](https://github.com/songdongsheng/asset-store/releases/tag/qemu-riscv64-linux), [x86_64-linux](https://github.com/songdongsheng/asset-store/releases/tag/qemu-x86_64-linux) and [x86_64-windows](https://github.com/songdongsheng/asset-store/releases/tag/qemu-x86_64-windows)
- [Alibaba Cloud Linux 4 - glibc 2.38](https://hub.docker.com/r/songdongsheng/alinux/tags?name=4) (aarch64, x86_64), the end of life date is [June 30, 2038](https://help.aliyun.com/en/alinux/product-overview/alibaba-cloud-linux-overview)
- [TencentOS Server 2.4 - glibc 2.17](https://hub.docker.com/r/songdongsheng/tencentos/tags?name=2.4) (aarch64, x86_64), the end of life date is [December 31, 2032](https://cloud.tencent.com/document/product/1397/110955)
- [TencentOS Server 3.3 - glibc 2.28](https://hub.docker.com/r/songdongsheng/tencentos/tags?name=3.3) (aarch64, x86_64), the end of life date is [December 31, 2032](https://cloud.tencent.com/document/product/1397/110955)
- [TencentOS Server 4.6 - glibc 2.38](https://hub.docker.com/r/songdongsheng/tencentos/tags?name=4.6) (aarch64, loongarch64, x86_64), the end of life date is [April 30, 2036](https://cloud.tencent.com/document/product/1397/110955)
- [Anolis OS 8.10 - glibc 2.28](https://hub.docker.com/r/songdongsheng/anolisos/tags?name=8.10) (aarch64, x86_64), the end of life date is [March 31, 2031](https://docs.openanolis.cn/document/detail/ojobfl8g)
- [Anolis OS 23.5 - glibc 2.38](https://hub.docker.com/r/songdongsheng/anolisos/tags?name=23.5) (**aarch64**, **loongarch64**, ⚠️*riscv64*, **x86_64**), the end of life date is [June 30, 2030](https://docs.openanolis.cn/document/detail/ojobfl8g)
- [OpenCloud OS 8.10 - glibc 2.28](https://hub.docker.com/r/songdongsheng/opencloudos/tags?name=8.10) (aarch64, x86_64), the end of life date is [May 31, 2029]( https://docs.opencloudos.org/en/release/oc_intro/)
- [OpenCloud OS 9.6 - glibc 2.38](https://hub.docker.com/r/songdongsheng/opencloudos/tags?name=9.6) (aarch64, loongarch64, x86_64), the end of life date is [April 30, 2033]( https://docs.opencloudos.org/en/release/oc_intro/)
- [openEuler 22.03 - glibc 2.34](https://hub.docker.com/r/songdongsheng/openeuler/tags?name=22.03) (aarch64, x86_64), the end of life date is [June 30, 2028](https://www.openeuler.org/en/other/lifecycle/)
- [openEuler 24.03 - glibc 2.38](https://hub.docker.com/r/songdongsheng/openeuler/tags?name=24.03) (**aarch64**, ⚠️*loongarch64*, ⚠️*riscv64*, **x86_64**), the end of life date is [June 30, 2032](https://atomgit.com/openeuler/release-management/issues/1110)

## Linux sysroot

### RHEL [release dates](https://access.redhat.com/articles/3078) & [life cycle](https://access.redhat.com/support/policy/updates/errata/)
#### RHEL 10 - GLIBC 2.39 - May 2035
<!--
podman run --rm -it --platform linux/$(uname -m) registry.access.redhat.com/ubi10

dnf --color always install -y binutils cpio file gcc-c++ less libxcrypt-devel tar vim xz

SOURCE_DATE_EPOCH=$(rpm -q --qf="%{BUILDTIME}\n" \
    glibc glibc-common glibc-devel kernel-headers libgcc libstdc++ libstdc++-devel libxcrypt libxcrypt-devel | sort -n | tail -1); \
SOURCE_DATE="$(date --utc --date="@${SOURCE_DATE_EPOCH}" +%Y%m%d)"
echo "SOURCE_DATE: ${SOURCE_DATE} (${SOURCE_DATE_EPOCH})"

source /etc/os-release; echo "Build from ${ID^^} ${VERSION_ID}"; echo "Build from ${REDHAT_SUPPORT_PRODUCT,,} ${VERSION_ID}"

cd $(mktemp -d); BUILD_SYS_ROOT=`pwd`; \
dnf --color never reinstall --setopt=install_weak_deps=False -y --downloadonly --downloaddir=. \
    glibc glibc-common glibc-devel kernel-headers libgcc libstdc++ libstdc++-devel libxcrypt libxcrypt-devel
-->
- [aarch64-linux-gnu.2.39 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.39)
    - [aarch64-linux-gnu.2.39-20261221 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.39-20261221)
    - [aarch64-linux-gnu.2.39-20261216 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.39-20261216)
    - [aarch64-linux-gnu.2.39-20261208 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.39-20261208)
- [s390x-linux-gnu.2.39 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.39)
    - [s390x-linux-gnu.2.39-20261221 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.39-20261221)
    - [s390x-linux-gnu.2.39-20261216 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.39-20261216)
    - [s390x-linux-gnu.2.39-20261208 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.39-20261208)
- [x86_64-linux-gnu.2.39 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.39)
    - [x86_64-linux-gnu.2.39-20261221 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.39-20261221)
    - [x86_64-linux-gnu.2.39-20261216 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.39-20261216)
    - [x86_64-linux-gnu.2.39-20261208 - RHEL 10.3](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.39-20261208)
#### RHEL 9 - GLIBC 2.34 - May 2032
- [aarch64-linux-gnu.2.34 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.34)
    - [aarch64-linux-gnu.2.34-20261221 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.34-20261221)
    - [aarch64-linux-gnu.2.34-20261216 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.34-20261216)
    - [aarch64-linux-gnu.2.34-20261210 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.34-20261210)
- [s390x-linux-gnu.2.34 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.34)
    - [s390x-linux-gnu.2.34-20261221 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.34-20261221)
    - [s390x-linux-gnu.2.34-20261216 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.34-20261216)
    - [s390x-linux-gnu.2.34-20261210 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.34-20261210)
- [x86_64-linux-gnu.2.34 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.34)
    - [x86_64-linux-gnu.2.34-20261221 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.34-20261221)
    - [x86_64-linux-gnu.2.34-20261216 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.34-20261216)
    - [x86_64-linux-gnu.2.34-20261210 - RHEL 9.9](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.34-20261210)

#### RHEL 8.10 - GLIBC 2.28 - May 2029
- [aarch64-linux-gnu.2.28 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.28)
    - [aarch64-linux-gnu.2.28-20261221 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.28-20261221)
    - [aarch64-linux-gnu.2.28-20261216 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.28-20261216)
    - [aarch64-linux-gnu.2.28-20261210 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.28-20261210)
- [s390x-linux-gnu.2.28 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.28)
    - [s390x-linux-gnu.2.28-20261221 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.28-20261221)
    - [s390x-linux-gnu.2.28-20261216 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.28-20261216)
    - [s390x-linux-gnu.2.28-20261210 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.28-20261210)
- [x86_64-linux-gnu.2.28 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.28)
    - [x86_64-linux-gnu.2.28-20261221 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.28-20261221)
    - [x86_64-linux-gnu.2.28-20261216 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.28-20261216)
    - [x86_64-linux-gnu.2.28-20261210 - RHEL 8.10](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.28-20261210)

#### RHEL 7.9 - GLIBC 2.17 (ELS)
- [aarch64-linux-gnu.2.17 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.17)
    - [aarch64-linux-gnu.2.17-20261231 - TencentOS Server 2.4](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.17-tencentos-2.4-20261231)
    - [aarch64-linux-gnu.2.17-20261217 - TencentOS Server 2.4](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.17-tencentos-2.4-20261217)
    - [aarch64-linux-gnu.2.17-20261031 - TencentOS Server 2.4](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.17-tencentos-2.4-20261031)
- [s390x-linux-gnu.2.17 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.17)
    - [s390x-linux-gnu.2.17-20240514 - RHEL 7](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.17-20240514)
- [x86_64-linux-gnu.2.17 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.17)
    - [x86_64-linux-gnu.2.17-20261231 - TencentOS Server 2.4](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.17-tencentos-2.4-20261231)
    - [x86_64-linux-gnu.2.17-20261217 - TencentOS Server 2.4](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.17-tencentos-2.4-20261217)
    - [x86_64-linux-gnu.2.17-20261031 - TencentOS Server 2.4](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.17-tencentos-2.4-20261031)

### SLES [release dates](https://en.wikipedia.org/wiki/SUSE_Linux_Enterprise) & [life cycle](https://www.suse.com/lifecycle/#product-suse-linux-enterprise-server)
#### [SLES 16.1 - GLIBC 2.40 - Nov 2028](https://www.suse.com/lifecycle/#product-suse-linux-enterprise-server)
- [aarch64-linux-gnu.2.40-sles-16.1 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.40-sles-16.1)
    - [aarch64-linux-gnu.2.40-sles-16.1-20261104](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.40-sles-16.1-20261104)
    - [aarch64-linux-gnu.2.40-sles-16.0-20261029](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.40-sles-16.0-20261029)
    - [aarch64-linux-gnu.2.40-sles-16.0-20260924](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.40-sles-16.0-20260924)
- [s390x-linux-gnu.2.40-sles-16.1 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.40-sles-16.1)
    - [s390x-linux-gnu.2.40-sles-16.1-20261104](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.40-sles-16.1-20261104)
    - [s390x-linux-gnu.2.40-sles-16.0-20261029](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.40-sles-16.0-20261029)
    - [s390x-linux-gnu.2.40-sles-16.0-20260924](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.40-sles-16.0-20260924)
- [x86_64-linux-gnu.2.40-sles-16.1 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.40-sles-16.1)
    - [x86_64-linux-gnu.2.40-sles-16.1-20261104](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.40-sles-16.1-20261104)
    - [x86_64-linux-gnu.2.40-sles-16.0-20261029](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.40-sles-16.0-20261029)
    - [x86_64-linux-gnu.2.40-sles-16.0-20260924](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.40-sles-16.0-20260924)

#### [SLES 15.7 - GLIBC 2.38 - Jul 2031](https://www.suse.com/lifecycle/#product-suse-linux-enterprise-server)
- [aarch64-linux-gnu.2.38-sles-15.7 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-sles-15.7)
    - [aarch64-linux-gnu.2.38-sles-15.7-20261222](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-sles-15.7-20261222)
    - [aarch64-linux-gnu.2.38-sles-15.7-20261113](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-sles-15.7-20261113)
    - [aarch64-linux-gnu.2.38-sles-15.7-20261001](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-sles-15.7-20261001)
- [s390x-linux-gnu.2.38-sles-15.7 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.38-sles-15.7)
    - [s390x-linux-gnu.2.38-sles-15.7-20261222](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.38-sles-15.7-20261222)
    - [s390x-linux-gnu.2.38-sles-15.7-20261113](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.38-sles-15.7-20261113)
    - [s390x-linux-gnu.2.38-sles-15.7-20261001](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.38-sles-15.7-20261001)
- [x86_64-linux-gnu.2.38-sles-15.7 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-sles-15.7)
    - [x86_64-linux-gnu.2.38-sles-15.7-20261222](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-sles-15.7-20261222)
    - [x86_64-linux-gnu.2.38-sles-15.7-20261113](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-sles-15.7-20261113)
    - [x86_64-linux-gnu.2.38-sles-15.7-20261001](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-sles-15.7-20261001)

#### [Leap 16.1 - GLIBC 2.40 - Oct 2028](https://en.opensuse.org/openSUSE:Roadmap)
- [aarch64-linux-gnu.2.40-leap-16.1 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.40-leap-16.1)
    - [aarch64-linux-gnu.2.40-leap-16.1-20261104](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.40-leap-16.1-20261104)
- [s390x-linux-gnu.2.40-leap-16.1 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.40-leap-16.1)
    - [s390x-linux-gnu.2.40-leap-16.1-20261104](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.40-leap-16.1-20261104)
- [x86_64-linux-gnu.2.40-leap-16.1 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.40-leap-16.1)
    - [x86_64-linux-gnu.2.40-leap-16.1-20261104](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.40-leap-16.1-20261104)

### Linux distribution based on GLIBC 2.38
#### [Anolis OS 23 - 2030](https://docs.openanolis.cn/document/detail/ojobfl8g)
- [aarch64-linux-gnu.2.38-anolis-23 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-anolis-23.5)
    - [aarch64-linux-gnu.2.38-20261221 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-anolis-23.5-20261221)
    - [aarch64-linux-gnu.2.38-20261120 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-anolis-23.5-20261120)
    - [aarch64-linux-gnu.2.38-20261104 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-anolis-23.5-20261104)
- [loongarch64-linux-gnu.2.38-anolis-23 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-anolis-23.5)
    - [loongarch64-linux-gnu.2.38-20261221 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-anolis-23.5-20261221)
    - [loongarch64-linux-gnu.2.38-20261120 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-anolis-23.5-20261120)
    - [loongarch64-linux-gnu.2.38-20261104 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-anolis-23.5-20261104)
- ⚠️[<text style="color : #E67E22">riscv64-linux-gnu.2.38-anolis-23</text> - **<text style="color : #7A52CC">RVA23U64</text> rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-anolis-23.5)
    - [riscv64-linux-gnu.2.38-20261221 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-anolis-23.5-20261221)
    - [riscv64-linux-gnu.2.38-20261120 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-anolis-23.5-20261120)
    - [riscv64-linux-gnu.2.38-20261104 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-anolis-23.5-20261104)
- [x86_64-linux-gnu.2.38-anolis-23 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-anolis-23.5)
    - [x86_64-linux-gnu.2.38-20261221 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-anolis-23.5-20261221)
    - [x86_64-linux-gnu.2.38-20261120 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-anolis-23.5-20261120)
    - [x86_64-linux-gnu.2.38-20261104 - Anolis OS 23.5](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-anolis-23.5-20261104)

#### [OpenCloud OS 9 - 2033](https://docs.opencloudos.org/en/release/oc_intro/)
- [aarch64-linux-gnu.2.38-opencloud-9.6 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-opencloud-9.6)
    - [aarch64-linux-gnu.2.38-20261231 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-opencloud-9.6-20261231)
    - [aarch64-linux-gnu.2.38-20261221 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-opencloud-9.6-20261221)
    - [aarch64-linux-gnu.2.38-20261031 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-opencloud-9.6-20261031)
- [loongarch64-linux-gnu.2.38-opencloud-9.6 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-opencloud-9.6)
    - [loongarch64-linux-gnu.2.38-20261231 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-opencloud-9.6-20261231)
    - [loongarch64-linux-gnu.2.38-20261221 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-opencloud-9.6-20261221)
    - [loongarch64-linux-gnu.2.38-20261031 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-opencloud-9.6-20261031)
- [x86_64-linux-gnu.2.38-opencloud-9.6 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-opencloud-9.6)
    - [x86_64-linux-gnu.2.38-20261231 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-opencloud-9.6-20261231)
    - [x86_64-linux-gnu.2.38-20261221 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-opencloud-9.6-20261221)
    - [x86_64-linux-gnu.2.38-20261031 - OpenCloud OS 9.6](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-opencloud-9.6-20261031)

#### [openEuler](https://atomgit.com/openeuler/release-management/issues/1110) [24.03 LTS - 2030](https://www.openeuler.org/en/other/lifecycle/)
- [aarch64-linux-gnu.2.38-openeuler-24.03 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-openeuler-24.03)
    - [aarch64-linux-gnu.2.38-20261223 - openEuler 24.03 (LTS-SP4)](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-openeuler-24.03-20261223)
    - [aarch64-linux-gnu.2.38-20261215 - openEuler 24.03 (LTS-SP4)](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-openeuler-24.03-20261215)
    - [aarch64-linux-gnu.2.38-20261207 - openEuler 24.03 (LTS-SP4)](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-openeuler-24.03-20261207)
- ⚠️[<text style="color : #E67E22">loongarch64-linux-gnu.2.38-openeuler-24.03 - **rolling**</text>](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-openeuler-24.03)
    - [*<text style="color : #E67E22">loongarch64-linux-gnu.2.38-20261221 - openEuler 24.03 (LTS-SP4)</text>*](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-openeuler-24.03-20261221)
    - [*<text style="color : #E67E22">loongarch64-linux-gnu.2.38-20261209 - openEuler 24.03 (LTS-SP4)</text>*](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-openeuler-24.03-20261209)
    - [*<text style="color : #E67E22">loongarch64-linux-gnu.2.38-20261130 - openEuler 24.03 (LTS-SP4)</text>*](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-openeuler-24.03-20261130)
- ⚠️[<text style="color : red">riscv64-linux-gnu.2.38-openeuler-24.03</text> - **<text style="color : #7A52CC">RVA23U64</text> rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-openeuler-24.03)
    - [<text style="color : red">riscv64-linux-gnu.2.38-20260206 - openEuler 24.03 (LTS-SP3)</text>](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-openeuler-24.03-20260206)
    - [<text style="color : red">riscv64-linux-gnu.2.38-20250627 - openEuler 24.03 (LTS-SP2)</text>](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-openeuler-24.03-20250627)
    - [*<text style="color : red">riscv64-linux-gnu.2.38-20241230 - openEuler 24.03 (LTS-SP1)*</text>](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-openeuler-24.03-20241230)
- [x86_64-linux-gnu.2.38-openeuler-24.03 - **rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-openeuler-24.03)
    - [x86_64-linux-gnu.2.38-20261223 - openEuler 24.03 (LTS-SP4)](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-openeuler-24.03-20261223)
    - [x86_64-linux-gnu.2.38-20261215 - openEuler 24.03 (LTS-SP4)](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-openeuler-24.03-20261215)
    - [x86_64-linux-gnu.2.38-20261207 - openEuler 24.03 (LTS-SP4)](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-openeuler-24.03-20261207)

### Performance-optimized
<!--
request a transition slot for glibc 2.43
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1141940

Bugs tagged glibc-2.43
https://bugs.debian.org/cgi-bin/pkgreport.cgi?tag=glibc-2.43;users=debian-glibc@lists.debian.org
-->
#### GLIBC [2.44](https://sourceware.org/git/?p=glibc.git;a=shortlog;h=refs/heads/release/2.44/master) with [GCC](https://gcc.gnu.org/gcc-17/changes.html) [17.x](https://github.com/gcc-mirror/gcc/commits/releases/gcc-17)
Compatible with **Debian 14**.
- aarch64-linux-gnu.2.44-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.44-xe)
    - [aarch64-linux-gnu.2.44-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.44-xe-20261230)
    - [aarch64-linux-gnu.2.44-xe-20261221](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.44-xe-20261221)
    - [aarch64-linux-gnu.2.44-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.44-xe-20261211)
- loongarch64-linux-gnu.2.44 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.44) ([Debian Forky/14](https://snapshot.debian.org/archive/debian/) - [linux-libc-dev](https://deb.debian.org/debian/pool/main/l/linux/?C=M;O=D), [gcc](https://deb.debian.org/debian/pool/main/g/gcc-17/?C=M;O=D), [glibc](http://deb.debian.org/debian/pool/main/g/glibc/?C=M;O=D) & [libxcrypt](https://deb.debian.org/debian/pool/main/libx/libxcrypt/?C=M;O=D))
    - [loongarch64-linux-gnu.2.44-20261223](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.44-20261223)
    - [loongarch64-linux-gnu.2.44-20261216](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.44-20261216)
- loongarch64-linux-gnu.2.44-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.44-xe)
    - [loongarch64-linux-gnu.2.44-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.44-xe-20261230)
    - [loongarch64-linux-gnu.2.44-xe-20261221](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.44-xe-20261221)
    - [loongarch64-linux-gnu.2.44-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.44-xe-20261211)
- riscv64-linux-gnu.2.44 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.44) ([Debian Forky/14](https://wiki.debian.org/DebianReleases) - [linux-libc-dev](https://packages.debian.org/forky/linux-libc-dev), [gcc](https://packages.debian.org/forky/gcc-17), [glibc](https://packages.debian.org/forky/libc6) & [libxcrypt](https://packages.debian.org/forky/libcrypt-dev))
    - [riscv64-linux-gnu.2.44-20261223](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.44-20261223)
    - [riscv64-linux-gnu.2.44-20261216](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.44-20261216)
- riscv64-linux-gnu.2.44-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.44-xe)
    - [riscv64-linux-gnu.2.44-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.44-xe-20261230)
    - [riscv64-linux-gnu.2.44-xe-20261221](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.44-xe-20261221)
    - [riscv64-linux-gnu.2.44-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.44-xe-20261211)
- s390x-linux-gnu.2.44-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.44-xe)
    - [s390x-linux-gnu.2.44-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.44-xe-20261230)
    - [s390x-linux-gnu.2.44-xe-20261221](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.44-xe-20261221)
    - [s390x-linux-gnu.2.44-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.44-xe-20261211)
- x86_64-linux-gnu.2.44-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.44-xe)
    - [x86_64-linux-gnu.2.44-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.44-xe-20261230)
    - [x86_64-linux-gnu.2.44-xe-20261221](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.44-xe-20261221)
    - [x86_64-linux-gnu.2.44-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.44-xe-20261211)

#### GLIBC [2.43](https://sourceware.org/git/?p=glibc.git;a=shortlog;h=refs/heads/release/2.43/master) with [GCC](https://gcc.gnu.org/gcc-16/changes.html) [16.x](https://github.com/gcc-mirror/gcc/commits/releases/gcc-16)
Compatible with **Ubuntu 26.04**.
- aarch64-linux-gnu.2.43-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.43-xe)
    - [aarch64-linux-gnu.2.43-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.43-xe-20261230)
    - [aarch64-linux-gnu.2.43-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.43-xe-20261218)
    - [aarch64-linux-gnu.2.43-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.43-xe-20261211)
- loongarch64-linux-gnu.2.43-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.43-xe)
    - [loongarch64-linux-gnu.2.43-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.43-xe-20261230)
    - [loongarch64-linux-gnu.2.43-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.43-xe-20261218)
    - [loongarch64-linux-gnu.2.43-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.43-xe-20261211)
- riscv64-linux-gnu.2.43-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.43-xe)
    - [riscv64-linux-gnu.2.43-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.43-xe-20261230)
    - [riscv64-linux-gnu.2.43-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.43-xe-20261218)
    - [riscv64-linux-gnu.2.43-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.43-xe-20261211)
- s390x-linux-gnu.2.43-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.43-xe)
    - [s390x-linux-gnu.2.43-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.43-xe-20261230)
    - [s390x-linux-gnu.2.43-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.43-xe-20261218)
    - [s390x-linux-gnu.2.43-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.43-xe-20261211)
- x86_64-linux-gnu.2.43-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.43-xe)
    - [x86_64-linux-gnu.2.43-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.43-xe-20261230)
    - [x86_64-linux-gnu.2.43-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.43-xe-20261218)
    - [x86_64-linux-gnu.2.43-xe-20261211](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.43-xe-20261211)

#### GLIBC [2.41](https://sourceware.org/git/?p=glibc.git;a=shortlog;h=refs/heads/release/2.41/master) with [GCC](https://gcc.gnu.org/gcc-14/changes.html) [14.x](https://github.com/gcc-mirror/gcc/commits/releases/gcc-14)
Compatible with **Debian 13**.
- aarch64-linux-gnu.2.41-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.41-xe)
    - [aarch64-linux-gnu.2.41-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.41-xe-20261230)
    - [aarch64-linux-gnu.2.41-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.41-xe-20261218)
    - [aarch64-linux-gnu.2.41-xe-20261205](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.41-xe-20261205)
- loongarch64-linux-gnu.2.41-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.41-xe)
    - [loongarch64-linux-gnu.2.41-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.41-xe-20261230)
    - [loongarch64-linux-gnu.2.41-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.41-xe-20261218)
    - [loongarch64-linux-gnu.2.41-xe-20261205](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.41-xe-20261205)
- riscv64-linux-gnu.2.41-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.41-xe)
    - [riscv64-linux-gnu.2.41-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.41-xe-20261230)
    - [riscv64-linux-gnu.2.41-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.41-xe-20261218)
    - [riscv64-linux-gnu.2.41-xe-20261205](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.41-xe-20261205)
- riscv64-linux-gnu.2.41 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.41) ([Debian Trixie/13](https://wiki.debian.org/DebianReleases) - [linux-libc-dev](https://packages.debian.org/trixie/linux-libc-dev), [gcc](https://packages.debian.org/trixie/gcc-14), [glibc](https://packages.debian.org/trixie/libc6) & [libxcrypt](https://packages.debian.org/trixie/libcrypt-dev))
    - [riscv64-linux-gnu.2.41-20261230](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.41-20261230)
    - [riscv64-linux-gnu.2.41-20261215](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.41-20261215)
    - [riscv64-linux-gnu.2.41-20261206](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.41-20261206)
- s390x-linux-gnu.2.41-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.41-xe)
    - [s390x-linux-gnu.2.41-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.41-xe-20261230)
    - [s390x-linux-gnu.2.41-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.41-xe-20261218)
    - [s390x-linux-gnu.2.41-xe-20261205](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.41-xe-20261205)
- x86_64-linux-gnu.2.41-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.41-xe)
    - [x86_64-linux-gnu.2.41-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.41-xe-20261230)
    - [x86_64-linux-gnu.2.41-xe-20261218](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.41-xe-20261218)
    - [x86_64-linux-gnu.2.41-xe-20261205](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.41-xe-20261205)

#### GLIBC [2.38](https://sourceware.org/git/?p=glibc.git;a=shortlog;h=refs/heads/release/2.38/master) with [GCC](https://gcc.gnu.org/gcc-12/changes.html) [12.5](https://gcc.gnu.org/onlinedocs/gcc-12.5.0/gcc/)
Compatible with **SLES 15**, **OpenCloudOS 9** (TencentOS Server 4), **AnolisOS 23** (Alibaba Cloud Linux 4), **openEuler 24.03**.
- aarch64-linux-gnu.2.38-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-xe)
    - [aarch64-linux-gnu.2.38-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-xe-20261230)
    - [aarch64-linux-gnu.2.38-xe-20261216](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-xe-20261216)
    - [aarch64-linux-gnu.2.38-xe-20261124](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.38-xe-20261124)
- loongarch64-linux-gnu.2.38-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-xe)
    - [loongarch64-linux-gnu.2.38-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-xe-20261230)
    - [loongarch64-linux-gnu.2.38-xe-20261216](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-xe-20261216)
    - [loongarch64-linux-gnu.2.38-xe-20261124](https://github.com/songdongsheng/asset-store/releases/tag/loongarch64-linux-gnu.2.38-xe-20261124)
- riscv64-linux-gnu.2.38-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-xe)
    - [riscv64-linux-gnu.2.38-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-xe-20261230)
    - [riscv64-linux-gnu.2.38-xe-20261216](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-xe-20261216)
    - [riscv64-linux-gnu.2.38-xe-20261124](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.38-xe-20261124)
- s390x-linux-gnu.2.38-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.38-xe)
    - [s390x-linux-gnu.2.38-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.38-xe-20261230)
    - [s390x-linux-gnu.2.38-xe-20261216](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.38-xe-20261216)
    - [s390x-linux-gnu.2.38-xe-20261124](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.38-xe-20261124)
- x86_64-linux-gnu.2.38-xe - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-xe)
    - [x86_64-linux-gnu.2.38-xe-20261230](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-xe-20261230)
    - [x86_64-linux-gnu.2.38-xe-20261216](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-xe-20261216)
    - [x86_64-linux-gnu.2.38-xe-20261124](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.38-xe-20261124)

### [Ubuntu](https://documentation.ubuntu.com/project/release-team/list-of-releases/) [ESM](https://ubuntu.com/security/esm) & [release cycle](https://ubuntu.com/about/release-cycle)
#### [Ubuntu 20.04 - Focal Fossa](https://wiki.ubuntu.com/FocalFossa/ReleaseNotes)
- aarch64-linux-gnu.2.31 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.31)
    - [aarch64-linux-gnu.2.31-20260313](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.31-20260313)
- riscv64-linux-gnu.2.31 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.31)
    - [riscv64-linux-gnu.2.31-20260313](https://github.com/songdongsheng/asset-store/releases/tag/riscv64-linux-gnu.2.31-20260313)
- s390x-linux-gnu.2.31 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.31)
    - [s390x-linux-gnu.2.31-20260313](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.31-20260313)
- x86_64-linux-gnu.2.31 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.31)
    - [x86_64-linux-gnu.2.31-20260313](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.31-20260313)

#### [Ubuntu 18.04 - Bionic Beaver](https://wiki.ubuntu.com/BionicBeaver/ReleaseNotes)
- aarch64-linux-gnu.2.27 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.27)
    - [aarch64-linux-gnu.2.27-20260313](https://github.com/songdongsheng/asset-store/releases/tag/aarch64-linux-gnu.2.27-20260313)
- s390x-linux-gnu.2.27 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.27)
    - [s390x-linux-gnu.2.27-20260313](https://github.com/songdongsheng/asset-store/releases/tag/s390x-linux-gnu.2.27-20260313)
- x86_64-linux-gnu.2.27 - [**rolling**](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.27)
    - [x86_64-linux-gnu.2.27-20260313](https://github.com/songdongsheng/asset-store/releases/tag/x86_64-linux-gnu.2.27-20260313)

## [FreeBSD](https://www.freebsd.org/releng/) sysroot
- [<text style="color : #2E9E5B">FreeBSD - 15.2 (2026-12-15 ~ 2027-09-30): aarch64, riscv64, x86_64</text>](https://github.com/songdongsheng/asset-store/releases/tag/freebsd-sysroot-15.2)
- [<text style="color : #2F77B3">FreeBSD - 15.1 (2026-06-16 ~ 2027-03-31): aarch64, riscv64, x86_64</text>](https://github.com/songdongsheng/asset-store/releases/tag/freebsd-sysroot-15.1)
- [<text style="color : red">~~FreeBSD - 15.0 (2025-12-02 ~ 2026-09-30): aarch64, riscv64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/freebsd-sysroot-15.0)
- [<text style="color : #7A52CC">FreeBSD - 14.6 (2027-03-09 ~ 2028-11-30): aarch64, riscv64, x86_64</text>](https://www.freebsd.org/releng/)
- [<text style="color : #2F77B3">FreeBSD - 14.5 (2026-09-08 ~ 2027-06-30): aarch64, riscv64, x86_64</text>](https://github.com/songdongsheng/asset-store/releases/tag/freebsd-sysroot-14.5)
- [<text style="color : #E67E22">FreeBSD - 14.4 (2026-03-10 ~ 2026-12-31): aarch64, riscv64, x86_64</text>](https://github.com/songdongsheng/asset-store/releases/tag/freebsd-sysroot-14.4)
- [<text style="color : red">~~FreeBSD - 14.3 (2025-06-10 ~ 2026-06-30): aarch64, riscv64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/freebsd-sysroot-14.3)
- [<text style="color : red">~~FreeBSD - 13.5 (2025-03-11 ~ 2026-04-30): aarch64, riscv64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/freebsd-sysroot-13.5)

## [NetBSD](https://www.netbsd.org/releases/formal.html) sysroot

- [<text style="color : #7A52CC">NetBSD - 12.0 (2028-??-??): **aarch64**, **riscv64**, **x86_64**</text>](https://www.netbsd.org/changes/changes-12.0.html)
- [<text style="color : #2E9E5B">NetBSD - 11.1 (2026-11-02): aarch64, <ins>*riscv64*</ins>, x86_64</text>](https://github.com/songdongsheng/asset-store/releases/tag/netbsd-sysroot-11.1)
- [<text style="color : red">~~NetBSD - 11.0 (2026-07-30): aarch64, <ins>*riscv64*</ins>, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/netbsd-sysroot-11.0)
- [<text style="color : #2F77B3">NetBSD - 10.2 (2026-09-15): aarch64, x86_64</text>](https://github.com/songdongsheng/asset-store/releases/tag/netbsd-sysroot-10.2)
- [<text style="color : red">~~NetBSD - 10.1 (2024-12-16): aarch64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/netbsd-sysroot-10.1)
- [<text style="color : red">~~NetBSD - 10.0 (2024-03-28): aarch64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/netbsd-sysroot-10.0)
- [<text style="color : red">~~NetBSD -  9.5 (2026-08-31): aarch64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/netbsd-sysroot-9.5)
- [<text style="color : red">~~NetBSD -  9.4 (2024-04-20): aarch64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/netbsd-sysroot-9.4)

## [OpenBSD](https://www.openbsd.org/faq/faq4.html#Download) sysroot
- [<text style="color : #2E9E5B">OpenBSD - 8.0 (2026-10-20 ~ 2027-11-01): aarch64, riscv64, x86_64</text>](https://github.com/songdongsheng/asset-store/releases/tag/openbsd-sysroot-8.0)
- [<text style="color : #2F77B3">OpenBSD - 7.9 (2026-05-19 ~ 2027-06-01): aarch64, riscv64, x86_64</text>](https://github.com/songdongsheng/asset-store/releases/tag/openbsd-sysroot-7.9)
- [<text style="color : red">~~OpenBSD - 7.8 (2025-10-22 ~ 2026-10-20): aarch64, riscv64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/openbsd-sysroot-7.8)
- [<text style="color : red">~~OpenBSD - 7.7 (2025-04-28 ~ 2026-05-19): aarch64, riscv64, x86_64~~</text>](https://github.com/songdongsheng/asset-store/releases/tag/openbsd-sysroot-7.7)
