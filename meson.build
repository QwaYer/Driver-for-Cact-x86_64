# ==============================================================================
# Driver-for-Cact — Meson build system (aggregator)
# ==============================================================================
#
#   meson setup build-meson
#   ninja -C build-meson drvrepo      # build every driver in drivers.list and
#                                     # pack the signed *.cctk into
#                                     # drvrepo.tar.zst
#   ninja -C build-meson distclean
#
# This repository owns no driver sources: every driver is an independent sibling
# Meson project (<Name>-for-Cact-x86_64) that stays where it is, so this
# aggregator only drives them — the same way CactOS-x86_64 drives the driver
# repos.  It is the non-network counterpart of Network-for-Cact-x86_64: the
# network modules travel in netdrvrepo, everything else in drvrepo.
# ==============================================================================

project('cactos-drivers',
  version: '3.0.0',
  meson_version: '>=1.0.0')

fs = import('fs')
bash = find_program('bash')
ninja = find_program('ninja')
python3 = find_program('python3')
zstd = find_program('zstd')

src_root = meson.project_source_root()
siblings = fs.parent(src_root)

# Path options are relative to this repository's root unless absolute.
_kern = get_option('kern_root')
kern_root = _kern.startswith('/') ? _kern : src_root / _kern

# drivers.list is this repository's manifest: one sibling repository name per
# line, the "-for-Cact-x86_64" suffix implied ('#' comments and blank lines
# ignored).
_driver_list = src_root / 'drivers.list'
if not fs.exists(_driver_list)
  error('driver list not found: ' + _driver_list)
endif
_driver_repos = []
foreach _line : fs.read(_driver_list).split('\n')
  _name = _line.split('#')[0].strip()
  if _name != ''
    _driver_repos += _name
  endif
endforeach

_opts = '-Dkern_root="' + kern_root + '"'

# ------------------------------------------------------------------------------
# drvrepo — the driver archive GRUB hands over as the `drvrepo` Multiboot2
# module and the kernel serves in place as /dev/drvrepo.
# ------------------------------------------------------------------------------
#
#   ninja -C build-meson drvrepo    # → drvrepo.tar.zst (repository root)
#
# Every driver in drivers.list is compiled, its .cctk signed (the kernel refuses
# an unsigned or stale-vermagic module) and packed under usr/lib/modules/ into a
# ustar+zstd archive — the same shape as firmrepo.tar.zst, so zstd+tar can
# stream one member out of /dev/drvrepo on demand and modload maps it.
#
# These modules deliberately do NOT go through <local_repo>/lib: the driver set
# rides on its own boot module, so the localbinrepo image is not what carries
# them.  The archive is built at the repository root and is gitignored (it is a
# build product).
drvrepo_tar    = src_root / 'drvrepo.tar.zst'
drvrepo_stage  = src_root / 'build-meson' / 'drvrepo'
drvrepo_moddir = drvrepo_stage / 'usr' / 'lib' / 'modules'

signer = kern_root / 'tools' / 'cact_sign.py'

_script_drv = (
  'set -o pipefail; ' +
  'rm -rf "' + drvrepo_stage + '"; mkdir -p "' + drvrepo_moddir + '"; ')

foreach _repo : _driver_repos
  _dir = siblings / (_repo + '-for-Cact-x86_64')
  # Configure the sibling driver on first use, then build its default target
  # (its .cctk) and collect it by extension — the module file name is the
  # driver's own business, not this aggregator's.
  _script_drv += (
    'd="' + _dir + '"; ' +
    'if [ ! -f "$d/cross/x86_64-cact-clang.ini" ]; then ' +
    'echo "drvrepo: driver repository not found: $d" >&2; exit 1; fi; ' +
    'if [ ! -f "$d/build-meson/build.ninja" ]; then ' +
    'meson setup "$d/build-meson" "$d" --cross-file "$d/cross/x86_64-cact-clang.ini" ' +
    _opts + '; else meson setup --reconfigure "$d/build-meson" "$d" ' + _opts + ' > /dev/null; fi; ' +
    ninja.full_path() + ' -C "$d/build-meson" || exit 1; ' +
    'if ! compgen -G "$d/build-meson/*.cctk" > /dev/null; then ' +
    'echo "drvrepo: no .cctk built by $d" >&2; exit 1; fi; ' +
    'cp -f "$d/build-meson"/*.cctk "' + drvrepo_moddir + '/"; ')
endforeach

# Sign, then pack with a read-back so a half-written archive (which would boot
# fine and only surface later as an empty /dev/drvrepo) is not left behind.
_script_drv += (
  'count=$(ls "' + drvrepo_moddir + '"/*.cctk 2>/dev/null | wc -l); ' +
  'if [ "$count" -eq 0 ]; then ' +
  'echo "drvrepo: no .cctk built — nothing to pack" >&2; exit 1; fi; ' +
  'for f in "' + drvrepo_moddir + '"/*.cctk; do ' +
  python3.full_path() + ' "' + signer + '" "$f"; done; ' +
  'want=$(tar --format=ustar -C "' + drvrepo_stage + '" -cf - usr | tar -tf -); ' +
  'rm -f "' + drvrepo_tar + '"; ' +
  'tar --format=ustar -C "' + drvrepo_stage + '" -cf - usr | ' +
  zstd.full_path() + ' -3 -q -o "' + drvrepo_tar + '" -; ' +
  'if ! got=$(' + zstd.full_path() + ' -dc "' + drvrepo_tar + '" | tar -tf -); then ' +
  'echo "drvrepo: the packed archive is not readable — dropping ' + drvrepo_tar + '" >&2; ' +
  'rm -f "' + drvrepo_tar + '"; exit 1; fi; ' +
  'if [ "$want" != "$got" ]; then ' +
  'echo "drvrepo: the packed archive does not match the stage — dropping ' + drvrepo_tar + '" >&2; ' +
  'rm -f "' + drvrepo_tar + '"; exit 1; fi; ' +
  'echo "drvrepo: wrote drvrepo.tar.zst ($count module(s))"; ')

run_target('drvrepo',
  command: [bash, '-c', _script_drv])

# Meson reserves "clean"; this drops both the packed archive and the staging
# tree (the sibling driver build dirs are left alone — they are shared with the
# integrator's build).
run_target('distclean',
  command: [bash, '-c', 'rm -rf "' + drvrepo_stage + '"; rm -f "' + drvrepo_tar + '"'])
