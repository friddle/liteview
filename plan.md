# LiteView Mac 编译支持计划

## 一、现状分析

### 1.1 当前支持情况

| 平台 | 状态 | 说明 |
|------|------|------|
| Linux | ✅ 支持 | 官方支持 openEuler、Ubuntu 等 |
| Mac | ❌ 不支持 | 构建脚本未适配 |
| Windows | ❌ 不支持 | 无 SDK 和构建脚本 |

### 1.2 阻碍因素

1. **构建脚本硬编码 Linux 路径**
   - `build_liteview.py` 使用 `/usr/bin/gn`, `/usr/bin/ninja`, `/usr/lib64/clang/17/include`
   - Sysroot 指向 `sdk_base/x86_64-unknown-linux-gnu`

2. **BUILD.gn 硬编码 Linux 配置**
   - `cflags` 包含 Linux 特定宏：`-DOS_LINUX`, `-DV8_OS_LINUX`, `-D_GNU_SOURCE`
   - `ldflags` 链接 Linux 特定库：`gtk-3`, `cairo`, `glib-2.0`, `ld-linux-x86-64.so.2`
   - `include_dirs` 包含 Linux sysroot 路径

3. **工具链配置**
   - `gn/toolchain/posix/livi_toolchain.gni` 专为 Linux 设计
   - Mac 工具链存在（`gn/toolchain/mac/`）但未集成

---

## 二、修改计划

### 阶段一：环境准备

#### 1.1 安装 Mac 依赖

```bash
# 使用 Homebrew 安装
brew install gn ninja llvm python3

# 可选：安装 depot_tools（包含 gn）
# git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
# export PATH="$PATH:/path/to/depot_tools"
```

#### 1.2 验证 Xcode 命令行工具

```bash
xcode-select --install
```

---

### 阶段二：构建脚本修改

#### 2.1 创建 `build_liteview_mac.py`

新建文件 `build_liteview_mac.py`，参考 Linux 版本但适配 Mac：

```python
#!/usr/bin/env python
"""Mac 版构建脚本"""

import argparse
import os
import subprocess
import sys
import shutil
import platform

def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('-o', '--output', 
                        help='输出目录',
                        default="out/macdebugx64")
    parser.add_argument('--is-component-build', 
                        default="true")
    parser.add_argument('--is-debug', 
                        default="false")
    parser.add_argument('--target-cpu', 
                        default="x64")
    
    args = parser.parse_args()
    current_dir = os.path.dirname(os.path.realpath(__file__))
    output = os.path.realpath(args.output)
    
    # Mac 使用系统 clang 或 Homebrew clang
    if os.path.exists('/opt/homebrew/opt/llvm/bin/clang'):
        clang_base_path = '/opt/homebrew/opt/llvm'
    elif os.path.exists('/usr/local/opt/llvm/bin/clang'):
        clang_base_path = '/usr/local/opt/llvm'
    else:
        clang_base_path = '/usr'  # 使用系统 clang
    
    # Mac 工具链路径
    gn = 'gn'  # 从 PATH 查找
    ninja = 'ninja'
    
    is_debug = args.is_debug
    target_cpu = args.target_cpu
    is_component_build = args.is_component_build
    custom_toolchain = '//gn/toolchain/mac:clang_x64'
    
    gn_args = {
        'is_debug': is_debug,
        'is_component_build': is_component_build,
        'target_cpu': f'"{target_cpu}"',
        'target_os': '"mac"',
        'is_clang': 'true',
        'is_livi_custom': 'true',
        'custom_toolchain': f'"{custom_toolchain}"',
        'clang_base_path': f'"{clang_base_path}"',
    }
    
    gn_args_str = ' '.join([f'{k}={v}' for k, v in gn_args.items()])
    gn_cmd = f'"{gn}" gen "{output}" --args="{gn_args_str}"'
    
    print('gn command: ' + gn_cmd)
    result = subprocess.call(gn_cmd, shell=True)
    
    if result == 0:
        ninja_cmd = f'"{ninja}" -C "{output}"'
        print('ninja command: ' + ninja_cmd)
        result = subprocess.call(ninja_cmd, shell=True)
    
    if result == 0:
        # 复制输出文件
        dst_dir_name = 'livi-browser-mac'
        dstdir = os.path.join(current_dir, dst_dir_name)
        shutil.rmtree(dstdir, ignore_errors=True)
        os.makedirs(dstdir)
        
        srcdir = os.path.join(current_dir, args.output)
        
        # Mac 可执行文件
        srcfile1 = os.path.join(srcdir, "liteview")
        dstfile1 = os.path.join(dstdir, "liteview")
        if os.path.exists(srcfile1):
            shutil.copy2(srcfile1, dstfile1)
        
        # Mac 动态库 (.dylib)
        srcfile2 = os.path.join(srcdir, "liblivicore.dylib")
        if not os.path.exists(srcfile2):
            srcfile2 = os.path.join(srcdir, "livicore")
        dstfile2 = os.path.join(dstdir, "liblivicore.dylib")
        if os.path.exists(srcfile2):
            shutil.copy2(srcfile2, dstfile2)
    
    return result

if __name__ == "__main__":
    sys.exit(main())
```

---

### 阶段三：GN 配置修改

#### 3.1 修改 `BUILD.gn` 支持平台条件编译

**3.1.1 修改 include_dirs**

```gn
import("sdkpath.gni")

# 平台判断
is_mac = target_os == "mac"
is_linux = target_os == "linux"

# ... projects 定义保持不变 ...

shared_library("livicore") {
  # Mac 特定 include 路径
  if (is_mac) {
    include_dirs = [
      "//",
      "//gen/",
      "//v8",
      "//v8/include",
      "//third_party/skia",
      "//third_party/icu/source/i18n",
      "//third_party/icu/source/common",
      "//third_party/zlib",
      "//third_party/libpng",
      "//third_party/libjpeg_turbo",
      "//third_party/libwebp/src/src",
      "//third_party/harfbuzz-ng/src/src",
      "//third_party/khronos",
      "//third_party/abseil-cpp",
      "//third_party/openssl/openssl/include",
      "//gpu",
      "//third_party/mesa_headers",
      "//gen/v8x64linux",
      "//gen/v8x64linux/include",
    ]
  } else {
    # Linux 原有配置
    include_dirs = [
      "$ndkIncludePath",
      "$sdkPath/include/c++/7.2.0",
      # ... 其他 Linux 路径 ...
    ]
  }
```

**3.1.2 修改 cflags**

```gn
  if (is_mac) {
    cflags = [
      "-fms-extensions",
      "-fvisibility=hidden",
      "-fPIC",
      "-fno-exceptions",
      
      # Mac 平台宏
      "-DOS_MACOSX",
      "-DOS_MAC",
      "-DV8_OS_MACOSX",
      "-DV8_TARGET_OS_MAC",
      
      # V8 配置
      "-DDYNAMIC_ANNOTATIONS_ENABLED=0",
      "-DBUILDING_V8_SHARED=1",
      "-DV8_INTL_SUPPORT",
      "-DV8_USE_EXTERNAL_STARTUP_DATA",
      "-DV8_ENABLE_WEBASSEMBLY",
      "-DV8_ALLOCATION_FOLDING",
      "-DV8_ALLOCATION_SITE_TRACKING",
      "-DV8_ADVANCED_BIGINT_ALGORITHMS",
      "-DV8_USE_ZLIB",
      "-DV8_HAVE_TARGET_OS",
      "-DV8_HOST_ARCH_X64",
      "-DV8_TARGET_ARCH_X64",
      "-DV8_EXTERNAL_CODE_SPACE",
      "-DV8_COMPRESS_POINTERS",
      "-DV8_COMPRESS_POINTERS_IN_SHARED_CAGE",
      "-DV8_31BIT_SMIS_ON_64BIT_ARCH",
      "-DCPPGC_CAGED_HEAP",
      "-DCPPGC_YOUNG_GENERATION",
      "-DCPPGC_POINTER_COMPRESSION",
      "-DV8_ENABLE_MAGLEV",
      
      # Skia 配置
      "-DSK_GL",
      "-DSK_SUPPORT_GPU=1",
      "-DSK_GRAPHITE_ENABLED",
      "-DSK_B32_SHIFT=16",
      "-DSK_G32_SHIFT=8",
      "-DSK_R32_SHIFT=0",
      "-DSK_A32_SHIFT=24",
      
      # ICU
      "-DU_STATIC_IMPLEMENTATION",
      "-DU_DEFINE_FALSE_AND_TRUE",
      
      # 其他
      "-DUSE_EGL",
      "-DENABLE_MB_MEDIA=1",
      "-mno-avx",
    ]
  } else {
    # Linux 原有 cflags
    cflags = [
      # ... 原有配置 ...
    ]
  }
```

**3.1.3 修改 ldflags**

```gn
  if (is_mac) {
    ldflags = [
      "-framework", "Cocoa",
      "-framework", "CoreFoundation",
      "-framework", "CoreGraphics",
      "-framework", "CoreText",
      "-framework", "Foundation",
      "-framework", "IOKit",
      "-framework", "OpenGL",
      "-framework", "QuartzCore",
      "-framework", "Security",
      "-framework", "AppKit",
      
      "-lstdc++",
      "-lpthread",
      "-ldl",
      "-lm",
      
      "-Wl,-rpath,@executable_path",
      "-Wl,-install_name,@rpath/liblivicore.dylib",
    ]
    
    if (is_component_build) {
      ldflags += ["-dynamiclib"]
    }
  } else {
    # Linux 原有 ldflags
    ldflags = [
      "-dynamic-linker",
      "/lib64/ld-linux-x86-64.so.2",
      # ... 原有配置 ...
    ]
  }
```

#### 3.2 修改 `sdkpath.gni` 支持多平台

```gn
# sdkpath.gni - 平台感知配置

declare_args() {
  if (target_os == "mac") {
    # Mac 不需要 sysroot
    sdkPath = ""
    sdkPath2 = ""
    ndkIncludePath = ""
  } else {
    # Linux 配置
    sdkPath = "sdk_base/x86_64-unknown-linux-gnu/x86_64-unknown-linux-gnu"
    sdkPath2 = "sdk_base/debian_sid_arm64_sysroot"
    ndkIncludePath = "/usr/lib64/clang/17/include"
  }
  
  v8dir = "v8"
  srcPath = "//"
}
```

---

### 阶段四：Mac 工具链集成

#### 4.1 创建 Mac 版 livi_toolchain

新建文件 `gn/toolchain/mac/livi_toolchain.gni`：

```gn
# Mac 专用 livi_toolchain
import("//gn/toolchain/toolchain.gni")
import("//gn/toolchain/cc_wrapper.gni")

template("livi_mac_toolchain") {
  toolchain(target_name) {
    assert(defined(invoker.cc), "livi_mac_toolchain must specify cc")
    assert(defined(invoker.cxx), "livi_mac_toolchain must specify cxx")
    
    toolchain_args = {
      forward_variables_from(invoker.toolchain_args, "*")
      host_toolchain = host_toolchain
    }
    
    if (defined(toolchain_args.cc_wrapper)) {
      toolchain_cc_wrapper = toolchain_args.cc_wrapper
    } else {
      toolchain_cc_wrapper = cc_wrapper
    }
    
    if (toolchain_cc_wrapper != "") {
      compiler_prefix = toolchain_cc_wrapper + " "
    } else {
      compiler_prefix = ""
    }
    
    cc = compiler_prefix + invoker.cc
    cxx = compiler_prefix + invoker.cxx
    ld = cxx  # Mac 使用 clang++ 链接
    
    lib_switch = "-l"
    lib_dir_switch = "-L"
    
    object_path = "{{target_out_dir}}/{{label_name}}/{{source_name_part}}.o"
    
    tool("cc") {
      depfile = "{{output}}.d"
      command = "$cc -MD -MF $depfile {{defines}} {{include_dirs}} {{cflags}} {{cflags_c}} -c {{source}} -o {{output}}"
      depsformat = "gcc"
      description = "CC {{output}}"
      outputs = [object_path]
    }
    
    tool("cxx") {
      depfile = "{{output}}.d"
      command = "$cxx -MD -MF $depfile {{defines}} {{include_dirs}} {{cflags}} {{cflags_cc}} -c {{source}} -o {{output}}"
      depsformat = "gcc"
      description = "CXX {{output}}"
      outputs = [object_path]
    }
    
    tool("alink") {
      ar = "ar"
      rspfile = "{{output}}.rsp"
      rspfile_content = "{{inputs}}"
      command = "rm -f {{output}} && $ar rcs {{output}} @$rspfile"
      description = "AR {{output}}"
      outputs = ["{{output_dir}}/{{target_output_name}}{{output_extension}}"]
      default_output_dir = "{{target_out_dir}}"
      default_output_extension = ".a"
      output_prefix = "lib"
    }
    
    tool("solink") {
      dylib = "{{output_dir}}/{{target_output_name}}{{output_extension}}"
      rspfile = "$dylib.rsp"
      rspfile_content = "{{inputs_newline}}"
      
      command = "$ld -dynamiclib -install_name @rpath/{{target_output_name}}{{output_extension}} {{ldflags}} -o \"$dylib\" -filelist \"$rspfile\" {{frameworks}} {{solibs}} {{libs}}"
      description = "SOLINK {{output}}"
      default_output_dir = "{{root_out_dir}}"
      default_output_extension = ".dylib"
      output_prefix = "lib"
      outputs = [dylib]
    }
    
    tool("link") {
      outfile = "{{output_dir}}/{{target_output_name}}{{output_extension}}"
      rspfile = "$outfile.rsp"
      rspfile_content = "{{inputs_newline}}"
      
      command = "$ld {{ldflags}} -o \"$outfile\" -filelist \"$rspfile\" {{frameworks}} {{solibs}} {{libs}}"
      description = "LINK $outfile"
      default_output_dir = "{{root_out_dir}}"
      outputs = [outfile]
    }
    
    tool("stamp") {
      command = stamp_command
      description = stamp_description
    }
    
    tool("copy") {
      command = copy_command
      description = copy_description
    }
    
    tool("action") {
      pool = "//gn/toolchain:action_pool($default_toolchain)"
    }
  }
}
```

#### 4.2 更新 `gn/toolchain/mac/BUILD.gn`

添加 livi_mac 工具链：

```gn
# 在现有内容后添加

import("//gn/toolchain/mac/livi_toolchain.gni")

livi_mac_toolchain("livi_mac_x64") {
  cc = "${clang_base_path}/bin/clang"
  cxx = "${clang_base_path}/bin/clang++"
  
  toolchain_args = {
    current_cpu = "x64"
    current_os = "mac"
    is_clang = true
  }
}

livi_mac_toolchain("livi_mac_arm64") {
  cc = "${clang_base_path}/bin/clang"
  cxx = "${clang_base_path}/bin/clang++"
  
  toolchain_args = {
    current_cpu = "arm64"
    current_os = "mac"
    is_clang = true
  }
}
```

---

### 阶段五：平台特定代码处理

#### 5.1 识别平台特定源文件

检查以下目录中的 Linux 特定代码：
- `linux/` - Linux 平台代码
- `ui/gl/` - OpenGL 相关
- `gpu/` - GPU 抽象层

#### 5.2 可能需要创建的 Mac 目录

```
mac/
├── gpu/
│   └── ... (Mac GPU 实现)
├── ui/
│   └── ... (Mac UI 实现)
└── ...
```

#### 5.3 条件编译源文件

在 `BUILD.gn` 中：

```gn
sources = [
  # 公共源文件...
]

if (is_mac) {
  sources += [
    "//mac/gpu/xxx.cc",
    "//mac/ui/yyy.cc",
  ]
} else {
  sources += [
    "//linux/gpu/xxx.cc",
    "//linux/ui/yyy.cc",
  ]
}
```

---

### 阶段六：依赖库处理

#### 6.1 第三方库检查

需要验证以下库在 Mac 上的兼容性：

| 库 | Linux | Mac | 备注 |
|---|-------|-----|------|
| V8 | ✅ | ✅ | 需调整编译参数 |
| Skia | ✅ | ✅ | 支持 Mac |
| ICU | ✅ | ✅ | 跨平台 |
| FreeType | ✅ | ⚠️ | Mac 可用 CoreText 替代 |
| OpenSSL/BoringSSL | ✅ | ✅ | 跨平台 |
| FFmpeg | ✅ | ✅ | 需 Mac 版本 |
| libyuv | ✅ | ✅ | 跨平台 |

#### 6.2 FFmpeg 处理

Mac 需要准备 FFmpeg 动态库：

```bash
# 使用 Homebrew 安装
brew install ffmpeg

# 或从源码编译
```

---

## 三、实施步骤

### 步骤 1：创建构建脚本
1. 创建 `build_liteview_mac.py`
2. 测试 GN 生成是否正常

### 步骤 2：修改 GN 配置
1. 修改 `sdkpath.gni` 添加平台判断
2. 修改 `BUILD.gn` 添加条件编译
3. 创建 `gn/toolchain/mac/livi_toolchain.gni`

### 步骤 3：处理平台特定代码
1. 识别 Linux 特定源文件
2. 创建 Mac 替代实现（如有必要）
3. 添加条件编译

### 步骤 4：处理依赖
1. 验证第三方库编译
2. 准备 Mac 版 FFmpeg

### 步骤 5：测试编译
```bash
python3 build_liteview_mac.py
```

### 步骤 6：调试与修复
1. 修复编译错误
2. 修复链接错误
3. 运行时测试

---

## 四、预估工作量

| 任务 | 预估时间 | 复杂度 |
|------|----------|--------|
| 构建脚本 | 2-4 小时 | 低 |
| GN 配置修改 | 4-8 小时 | 中 |
| 工具链集成 | 2-4 小时 | 中 |
| 平台代码处理 | 8-16 小时 | 高 |
| 依赖库处理 | 4-8 小时 | 中 |
| 调试与修复 | 16-40 小时 | 高 |
| **总计** | **36-80 小时** | |

---

## 五、风险与注意事项

### 5.1 主要风险

1. **平台 API 差异**
   - Linux 使用 GTK/Wayland，Mac 使用 Cocoa
   - 需要重写或抽象 UI 层

2. **GPU 抽象**
   - Mac 使用 Metal，Linux 使用 OpenGL/Vulkan
   - Skia 支持两者，但需要正确配置

3. **字体渲染**
   - Linux 使用 FreeType，Mac 使用 CoreText
   - 可能需要条件编译

4. **第三方库版本**
   - Mac 和 Linux 的库版本可能不同
   - 需要确保 API 兼容

### 5.2 建议

1. **渐进式开发**
   - 先实现基础编译
   - 逐步添加功能

2. **保持 Linux 兼容**
   - 使用条件编译而非替换
   - 确保修改不影响 Linux 构建

3. **参考 Chromium**
   - 该项目基于 Chromium
   - 可参考 Chromium 的 Mac 构建配置

---

## 六、文件修改清单

### 新建文件
- [ ] `build_liteview_mac.py` - Mac 构建脚本
- [ ] `gn/toolchain/mac/livi_toolchain.gni` - Mac 工具链定义
- [ ] `mac/` - Mac 平台特定代码（按需）

### 修改文件
- [ ] `sdkpath.gni` - 添加平台判断
- [ ] `BUILD.gn` - 添加条件编译
- [ ] `gn/toolchain/mac/BUILD.gn` - 添加 livi 工具链

---

## 七、参考资料

1. [Chromium Mac Build](https://chromium.googlesource.com/chromium/src/+/main/docs/mac_build_instructions.md)
2. [GN Cross Compilation](https://gn.googlesource.com/gn/+/main/docs/cross_compiles.md)
3. [V8 Building](https://v8.dev/docs/build)
4. [Skia Mac Build](https://skia.org/docs/user/build/)
