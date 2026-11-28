# lazycat-directory-picker

用于懒猫微服应用的 Vue 3 目录选择组件。它只负责界面和目录选择协议；目录安全与枚举由配套的 Go 模块完成。

配套模块：`github.com/gzg1984/lazycat-directory-picker-go`

## 安装

```bash
npm install lazycat-directory-picker
```

同时引入配套 Go 模块：

```bash
go get github.com/gzg1984/lazycat-directory-picker-go
```

## Vue 使用

```vue
<script setup>
import { ref } from 'vue'
import LazycatDirectoryPicker from 'lazycat-directory-picker'

const path = ref('')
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
  />
</template>
```

组件事件：

- `v-model`：相对目录字符串，例如 `Movies` 或 `/`。
- `change(selection)`：完整选择对象：

```json
{
  "path": "Movies",
  "internal": true,
  "externalDeviceName": ""
}
```

外部存储时，`internal` 为 `false`，`externalDeviceName` 为选中的设备名。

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

必须成套引入；npm 组件的 `apiBase` 应与 Go 模块的 `RoutePrefix`一致。

## API 协议

```text
GET /api/directory-picker/devices
GET /api/directory-picker/options?internal=true&dir=Movies
GET /api/directory-picker/options?internal=false&external_device_name=USB1&dir=Movies
```

目录响应：

```json
{
  "dir": "Movies",
  "internal": true,
  "external_device_name": "",
  "entries": [
    { "name": "Action", "isDir": true, "size": 0 }
  ]
}
```
