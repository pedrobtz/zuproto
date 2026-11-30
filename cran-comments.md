# zuproto 0.1.1

This patch release fixes the problems in the CRAN team's email of
2026-11-28 (Prof Brian Ripley), to be corrected before 2026-12-19: the
two significant `-Warray-bounds` warnings that GCC 16 reports when
installing 0.1.0 on r-devel-linux-x86_64-debian-gcc and
r-devel-linux-x86_64-fedora-gcc, shown on
<https://cran.r-project.org/web/checks/check_results_zuproto.html>.

GCC 16's new `-fspeculatively-call-stored-functions` (on at `-O2`)
inlined the package's counting allocator into upb's indirect free calls,
on a path that never runs, and `-Warray-bounds` then flagged it. The
allocator is now marked `noinline`; behaviour is unchanged.

## R CMD check results

0 errors | 0 warnings | 1 note

* Days since last update: 2. This update follows 0.1.0 quickly because
  it fixes the installation warnings above, as the CRAN team asked.

## Test environments

The package's continuous integration (pedrobtz/r-actions) runs `R CMD check
--as-cran` on:

* macOS, Windows and Ubuntu, R-release; Ubuntu, R-oldrel-1; Windows,
  R-devel;
* the R-hub `clang23`, `ubuntu-clang` and `ubuntu-gcc16` R-devel containers,
  the GCC 16 one with `-Wall -pedantic`;
* without suggested packages (`nosuggests`, Fedora 44 with GCC 16.2.1 and
  the fedora-gcc flags) and without long doubles (`nold`).

Both GCC 16 legs reproduced CRAN's two warnings on 0.1.0 and are clean on
0.1.1. CI also runs the package under ASan, UBSan, valgrind, gctorture,
rchk and LTO, and Protocol Buffers' own conformance suite.

## Reverse dependencies

There are no reverse dependencies.
