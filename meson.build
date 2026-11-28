project('wren', 'c')

cc = meson.get_compiler('c')
libm = cc.find_library('m', required: true)

inc_build = [include_directories('src/include/'), 
            include_directories('src/optional/'),
            include_directories('src/vm/')]

inc_lib = [include_directories('src/include/')]
        
src = ['src/vm/wren_compiler.c', 'src/vm/wren_core.c', 'src/vm/wren_debug.c', 
        'src/vm/wren_primitive.c', 'src/vm/wren_utils.c', 'src/vm/wren_value.c',
        'src/vm/wren_vm.c', 'src/optional/wren_opt_meta.c', 
        'src/optional/wren_opt_random.c']
        
libwren_so = shared_library('wren', src, include_directories : inc_build,
                          dependencies : libm)

libwren_a = static_library('wren', src, include_directories : inc_build,
                          dependencies : libm)
libwren_dep = declare_dependency (include_directories : inc_lib,
    link_with : libwren_a)
