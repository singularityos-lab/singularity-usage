project('singularity-usage', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-usage"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep   = dependency('sit-1')
  gee_dep   = dependency('gee-0.8')
  posix_dep = meson.get_compiler('vala').find_library('posix')
  m_dep     = meson.get_compiler('c').find_library('m', required: false)

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  executable('singularity-usage',
    files('legacy/src/scanner.vala', 'legacy/src/rings.vala', 'legacy/src/window.vala', 'legacy/src/agent_intents.vala', 'legacy/src/app.vala'),
    dependencies: [gtk_dep, gee_dep, posix_dep, m_dep, libsingularity_dep],
    install: true
  )

  shared_module('singularity-usage-widget',
    files('legacy/free_space_widget.vala'),
    dependencies: [gtk_dep, gee_dep, m_dep, dependency('gio-unix-2.0'), libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )

  scanner_test = executable('usage-test',
    files('legacy/src/scanner.vala', 'legacy/tests/scanner_test.vala'),
    dependencies: [gee_dep, posix_dep, dependency('gio-2.0'), libsingularity_dep],
  )
  test('usage', scanner_test)
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-usage', check: true)
  custom_target('singularity-usage',
    output: 'singularity-usage',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-usage',
              '--backend', 'llvm', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-usage',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

foundation_widget = get_option('foundation_widget')

if not get_option('legacy_vala') and foundation_widget == ''
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'widget', check: true)
  widget_bundle = custom_target('widget-bundle',
    output: 'widget-bundle',
    command: [find_program('foundationc'), 'build-library', meson.current_source_dir() / 'widget',
              '--backend', 'llvm', '--kind', 'shared', '--abi', 'fn', '-o', '@OUTPUT@'],
    build_always_stale: true
  )
  custom_target('widget-module',
    input: widget_bundle,
    output: 'libsingularity-usage-widget.so',
    command: ['cp', '@INPUT@' / 'lib' / 'libusagewidget.so', '@OUTPUT@'],
    build_by_default: true,
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
elif not get_option('legacy_vala')
  install_data(foundation_widget,
    rename: 'libsingularity-usage-widget.so',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
endif

install_data('widget/dev.sinty.usage.free-space.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

install_data('data/dev.sinty.usage.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/icons/dev.sinty.usage.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.usage.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
