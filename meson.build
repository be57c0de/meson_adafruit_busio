project('AdafruitBusIO', 'c', 'cpp',
  default_options : [
    'buildtype=minsize',
    'b_lto=true',
    'cpp_rtti=false',
    'cpp_eh_=none',
    'c_std=gnu11',
    'cpp_std=gnu++11',
    'b_staticpic=false',
  ],
)

assert(meson.is_cross_build(), 'Arduino projects can only be built in a cross build environment.')

adafruit_busio_inc_dir = [
  '.',
]

adafruit_busio_lib = static_library(meson.project_name(),
  include_directories: adafruit_busio_inc_dir,
  sources: [ 
    'Adafruit_I2CDevice.cpp',
  ],
  dependencies : [
    subproject('arduinocore-avr').get_variable('arduinocore_dep'),
    subproject('arduinocore-avr').get_variable('arduinocore_main_dep'),
    subproject('arduinocore-avr').get_variable('arduinocore_wire_dep'),
  ],
)

adafruit_busio_dep = declare_dependency(
  link_with: adafruit_busio_lib,
  include_directories: adafruit_busio_inc_dir,
)
