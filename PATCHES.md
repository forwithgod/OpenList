# OpenList 115 驱动补丁（v4.2.10）

`openlist.exe` 基于官方 `OpenListTeam/OpenList` **v4.2.10** 打了 115 驱动补丁后编译的 **Windows amd64** 版（含官方 Web UI）。
补丁已提交到 fork：<https://github.com/forwithgod/OpenList/tree/fix/115-upload-stability>
（分支基于 tag `v4.2.10`，起始 commit `a97d40c`）。

目的只有一个：**让 115 上传不再卡在 97%**。改动只在 `drivers/115/` 两个文件。

## 1. 改了什么

### ① 单请求 PUT 阈值：10MB → 3GB

`drivers/115/driver.go`（`Put`，约 213 行）

```go
// 原版：只对 <= 10MB 的文件用单请求 OSS PUT
if stream.GetSize() <= 10*utils.MB {

// 补丁：<= 3GB 走单请求，>3GB 一律走分片
if stream.GetSize() <= 3*utils.GB {
```

**原因**：115 对 3GB 以上的单请求 PUT 常在 95% 停止读取或收尾不返回，而 OpenList 的 HTTP client
超时是 `48 小时`（`internal/net/serve.go`），于是任务会“假活”很久。

### ② 分片大小固定 64MB

`drivers/115/util.go`（`UploadByMultipart`，约 310 行）

```go
// 原版：SplitFile(fileSize) —— 按片数切（<1GB 分 1000 片 … >9GB 分 10000 片）
if chunks, err = SplitFile(fileSize); err != nil {

// 补丁：按固定大小切，3.3GB = 54 片
if chunks, err = SplitFileByPartSize(fileSize, 64*utils.MB); err != nil {
```

**原因**：3.3GB 原本会被切成约 4000 片（~0.8MB/片），带签名的请求开销巨大；64MB 在 OSS 允许范围（100KB～5GB，最多 10000 片）。

### ③ 分片合并前按分片号排序

`drivers/115/util.go`（`CompleteMultipartUpload` 之前，约 489 行）

```go
sort.Slice(parts, func(i, j int) bool { return parts[i].PartNumber < parts[j].PartNumber })
```

**原因**：分片并发/乱序完成时 `parts` 顺序不确定，直接 Complete 可能拼错。同时新增 `"sort"` import。

### ④ 单线程顺序上传 —— v4.2.10 上游已自带，无需改

`drivers/115/util.go` 已有：

```go
options.ThreadsNum = 1                       // 固定单线程
oss.EnableSha1(), oss.Sequential(), oss.WithContext(uploadCtx),
```

多线程并发读 hybrid cache 会 panic（`slice bounds out of range [:24782] with capacity 144`），所以保持原样。

## 2. 没有改的地方（要知道）

- `internal/net/serve.go` 的 `http.Client{Timeout: 48 * time.Hour}` 保留原样。
  所以单请求卡住时**不会自己报错**，必须靠外部 `task_guard.py` 按进度判定（≥95% 且 15 分钟不动 → 取消）。
- 115 Open（OAuth）驱动仍是 `770004`，只能用 **115 Cloud（Cookie）**。
- copy 任务队列在内存，**重启 OpenList 会丢任务**；靠 `finalize.py` / `bulk_copy.py --all` 重投兜底。

## 3. 重新编译

官方 `go.mod` 要求 Go 1.26+（toolchain 1.27），无需额外资源（Web UI 已内嵌）：

```powershell
$env:GOPROXY = "https://goproxy.cn,direct"
$env:CGO_ENABLED = "0"
git clone -b fix/115-upload-stability https://github.com/forwithgod/OpenList.git
cd OpenList
go build -trimpath -ldflags "-s -w" -o openlist.exe .
```

编译后替换 `Program Files (x86)\OpenList-Desktop\openlist.exe`，再执行
`tools\watch_openlist.bat`（或任务计划里的 Watchdog / `New-Item tools\restart.flag` + `schtasks /Run /TN OpenList-Watchdog`）重启即可。

## 4. 验证

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" http://127.0.0.1:5244/ping    # 200
# 传一个 >3GB 文件，观察任务进度是否按 64MB 步进、能否到 100%
```
