project('nmn', ['vala', 'c'], version: '1.6', default_options: ['warning_level=2'])

gtk4_dep = dependency('gtk4')
cairo_dep = dependency('cairo')

executable(
  'nmn',
  'nmn.vala',
  dependencies: [gtk4_dep, cairo_dep],
  install: true,
)
