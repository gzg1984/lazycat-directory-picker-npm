# lazycat-directory-picker

Vue 3 通用目录/文件选择组件，用于懒猫微服应用。

该模块只负责：

- 浏览懒猫内部存储目录
- 浏览外部存储设备及其目录
- 按扩展名过滤普通文件
- 返回用户选择的目录或文件

该模块不负责仓库记录、ISO 索引、数据库、文件复制、上传或应用业务接口。应用应在组件事件中调用自己的业务逻辑。

配套 Go 模块：`github.com/gzg1984/lazycat-directory-picker-go`

## 安装

```bash
npm install lazycat-directory-picker
go get github.com/gzg1984/lazycat-directory-picker-go
```

建议成套固定版本使用；版本升级前先确认 Go 和 npm 模块的配套标签。

## 目录选择

```vue
<script setup>
import { ref } from 'vue'
import LazycatDirectoryPicker from 'lazycat-directory-picker'

const path = ref('/')
const selection = ref({
  internal: true,
  externalDeviceName: ''
})
</script>

<template>
  <LazycatDirectoryPicker
    v-model="path"
    :selection="selection"
    api-base="/api/directory-picker"
    @change="onDirectoryChange"
  />
</template>
```

目录模式的 `change` payload：

```json
{
  "path": "ISO",
  "internal": true,
  "externalDeviceName": ""
}
```

## 文件选择

```vue
<script setup>
import { ref } from 'vue'
import LazycatDirectoryPicker from 'lazycat-directory-picker'

const selectedFile = ref('')

function onFileSelected(file) {
  // 在应用中调用业务接口：
  // POST /api/import-file { path: file.path }
  console.log(file)
}
</script>

<template>
  <LazycatDirectoryPicker
    v-model="selectedFile"
    mode="files"
    :file-extensions="['iso']"
    api-base="/api/directory-picker"
    @file-selected="onFileSelected"
  />
</template>
```

文件模式的 `file-selected` payload：

```json
{
  "path": "ISO/ubuntu.iso",
  "name": "ubuntu.iso",
  "size": 6482409472,
  "internal": true,
  "externalDeviceName": ""
}
```

注意：

- `file-extensions` 不区分大小写。
- `['iso']` 和 `['.iso']` 都合法。
- 未传 `file-extensions` 时可列出普通文件，但不会限制扩展名。
- 点击目录会进入目录；点击文件只触发选择事件，不执行业务操作。

## Props

| Prop | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `modelValue` / `v-model` | `string` | `''` | 当前目录或选择的文件相对路径 |
| `selection` | `object` | `null` | 初始存储选择 |
| `apiBase` | `string` | `/api/directory-picker` | Go 模块路由前缀 |
| `mode` | `'directory' \| 'files'` | `'directory'` | 浏览目录或目录与过滤后的文件 |
| `fileExtensions` | `string[]` | `[]` | 文件扩展名过滤列表 |
| `disabled` | `boolean` | `false` | 禁用浏览和选择 |
| `labels` | `object` | 内置英文 | 界面文案覆盖 |

## Events

| Event | Payload | 说明 |
| --- | --- | --- |
| `update:modelValue` | `string` | 支持 `v-model` |
| `change` | directory or file object | 浏览目录或选择文件 |
| `file-selected` | file object | 文件模式下点击文件 |

## 配套 Go 服务

```go
import directorypicker "github.com/gzg1984/lazycat-directory-picker-go"

picker := directorypicker.New(directorypicker.Config{
	InternalRoot:         "/lzcapp/run/mnt/home",
	ExternalRoot:         "/lzcapp/media",
	ExcludedExternalDirs: []string{"RemoteFS"},
	RoutePrefix:          "/api/directory-picker",
})
picker.Register(router)
```

Go 模块接口：

```text
GET /api/directory-picker/devices
GET /api/directory-picker/options?internal=true&dir=ISO
GET /api/directory-picker/options?internal=true&dir=ISO&include_files=true&extensions=iso
GET /api/directory-picker/options?internal=false&external_device_name=USB1&dir=ISO&include_files=true&extensions=iso
```

目录响应：

```json
{
  "dir": "ISO",
  "internal": true,
  "external_device_name": "",
  "entries": [
    { "name": "Movies", "isDir": true, "size": 0 },
    { "name": "ubuntu.iso", "isDir": false, "size": 6482409472 }
  ]
}
```

## 懒猫仓库兼容接口

已有仓库接口可继续使用：

```vue
<LazycatDirectoryPicker
  v-model="path"
  api-base="/api/repos/1/path"
/>
```

组件会自动将请求映射为：

```text
GET /api/repos/1/path/external-devices
GET /api/repos/1/path/options?internal=true&dir=Movies
```

此兼容模式只支持目录响应。如果需要在仓库兼容接口中列出文件，应用后端必须让该接口支持 `include_files=true` 与 `extensions=` 参数。
