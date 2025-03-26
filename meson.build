# Copyright (C) 2025 Rob Hall
# SPDX-License-Identifier: MIT

project('zimg', 'c', 'cpp',
  version: '3.99.0',
  license: 'WTFPL',
  meson_version: '>= 0.55.0',
  default_options: ['buildtype=release',
                    'b_ndebug=if-release',
                    'c_std=c99',
                    'cpp_std=c++17',
                    'warning_level=2'])

cc = meson.get_compiler('c')
cpp = meson.get_compiler('cpp')
windows_msvc = cpp.get_argument_syntax() == 'msvc'
fs = import('fs')

args = []
link_args = []

args += get_option('graphengine_api') ? '-DGRAPHENGINE_IMPL_NAMESPACE=zimg' : []
graphengine_api_args = get_option('graphengine_api') ? '-DZIMG_GRAPHENGINE_API' : []

if not fs.is_file('graphengine/include/graphengine/graph.h')
  error('graphengine submodule is not available.\nUse \'git submodule update --init\' to download it.')
endif

if windows_msvc
  args += ['-D_CRT_SECURE_NO_WARNINGS', '-D_CRT_NONSTDC_NO_WARNINGS']
else
  args += cpp.get_supported_arguments('-Wno-unused-parameter', '-Wno-missing-field-initializers')
endif

if get_option('debug')
  args += cpp.get_supported_arguments('-g3', '-ggdb')
endif

if cpp.get_id() == 'gcc' and get_option('optimization') == '0'
  args += '-O1'
endif

if get_option('simd')
  if host_machine.cpu_family() == 'x86_64'
    args += '-DZIMG_X86'
    if cpp.get_id() == 'msvc'
      avx2_args = '/arch:AVX2'
      avx512_args = '/arch:AVX512'
      avx512vnni_args = '/arch:AVX512'
    elif cpp.get_id() == 'clang-cl'
      avx2_args = ['/clang:-mavx2', '/clang:-mf16c', '/clang:-mfma', '/clang:-mtune=haswell']
      avx512_base = ['/clang:-mavx512f', '/clang:-mavx512cd', '/clang:-mavx512vl', '/clang:-mavx512bw', '/clang:-mavx512dq']
      avx512_args = avx512_base + ['/clang:-mtune=skylake-avx512']
      avx512vnni_args = avx512_base + ['/clang:-mavx512vnni', '/clang:-mtune=cascadelake']
    else
      sse_args = '-msse'
      sse2_args = '-msse2'
      avx_args = ['-mavx', '-mtune=sandybridge']
      f16c_args = ['-mavx', '-mf16c', '-mtune=ivybridge']
      avx2_args = ['-mavx2', '-mf16c', '-mfma', '-mtune=haswell']
      avx512_base = ['-mavx512f', '-mavx512cd', '-mavx512vl', '-mavx512bw', '-mavx512dq']
      avx512_args = avx512_base + [cpp.get_supported_arguments('-mtune=skylake-avx512')]
      avx512vnni_args = avx512_base + ['-mavx512vnni'] + cpp.get_supported_arguments('-mtune=cascadelake')
    endif
  elif host_machine.cpu_family() == 'aarch64'
    args += '-DZIMG_ARM'
  endif
endif

if host_machine.system() in ['windows', 'cygwin'] and (not windows_msvc) and cc.sizeof('void *') == 4
  link_args += '-Wl,--kill-at'
endif

if host_machine.system() == 'cygwin'
  args += '-D_POSIX_C_SOURCE=200809L'
endif

libm = cc.find_library('m', required: false)

add_project_arguments(args, language: ['c', 'cpp'])
add_project_link_arguments(link_args, language: ['c', 'cpp'])

subdir('src/zimg')
subdir('doc/example')
subdir('src/testcommon')
subdir('src/testapp')

if get_option('unit_tests')
  subdir('test')
endif

install_data('ChangeLog', 'COPYING',
  install_dir: get_option('datadir') / 'doc/zimg')
