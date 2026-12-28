# BIZHIXIA2 格式与对接（2026-12-29 定版，213 张已按此重加密）

## 格式（唯一正本，App/Worker/脚本必须一致）
- 包名仍 `.tendies`。头 36 字节，整头作 AES-GCM 的 AAD：
  - 0..9   magic `"BIZHIXIA2"`
  - 9..11  keyVersion 大端 uint16（当前 2）
  - 11     flags = 0
  - 12..28 salt 16 字节每包随机
  - 28..36 明文长度大端 uint64
- 36 起：nonce 12 + AES-256-GCM 密文 + tag 16
- 每包钥匙 = HKDF-SHA256(ikm=主钥匙32B, salt=salt16, info="BIZHIXIA2-key-v2", L=32)
- 主钥匙不在 App：Worker 机密 `DECRYPT_KEY` 与香港 `/root/.bizhixia2_key` 同一把；
  注册/登入/refresh//decrypt-key 按账号发 `{decryptKey(hex64), keyVersion:2}`，
  App 存钥匙串、本地解密（下载不整包试解、不等服务器，不拖慢下载）。
- 参考实现：`bizhixia2.py`（本目录）、Worker `win97-submit/src/index.js` encryptPackage。

## ⚠️ App 现状对不上（win97-build63/ZyLoveCrypto.swift，须改）
现 App 写的是头32=魔数9+随机15+长度8、主钥匙直接 AES。213 张新包和 Worker
上传加密都是上面 36 字节+HKDF 版，App 照现写法解不开。改法（只动 v2 分支）：
```swift
// decrypt v2:
guard package.count >= 36 + 12 + 16 else { throw Error.tooShort }
let header = package.prefix(36)
let salt = header.dropFirst(12).prefix(16)
let key = HKDF<SHA256>.deriveKey(
    inputKeyMaterial: SymmetricKey(data: serverKey),
    salt: Data(salt), info: Data("BIZHIXIA2-key-v2".utf8), outputByteCount: 32)
let body = package.dropFirst(36)
let plaintext = try AES.GCM.open(try AES.GCM.SealedBox(combined: body),
                                 using: key, authenticating: header)
let expectedLength = header.dropFirst(28).withUnsafeBytes {
    $0.load(as: UInt64.self).bigEndian }
// encryptServer 同理：头 = 魔数9 + keyVersion2大端(2) + 0 + salt16 + 长度8大端
```

## 目录双轨（过渡不锁死）
- 每条新增：`package2` = `https://hk.zytendies.cc.cd/wallpapers2/<文件名>.tendies`，
  `enc2:"BIZHIXIA2"`，`keyVersion:2`。`package` 旧地址原样保留（旧版 App 照下旧包）。
- 新版 App 下载优先 `package2`（有钥匙时），没有 package2 的条目走 `package`。
  ⚠️ 现 App CatalogItem 还没解码 package2，须加可选字段并在 download() 优先用它；
  package2 是香港直链，mirrorURLs 拆不出仓库会原样返回这一条，正好只走香港。
- 新上传（空间/App/投稿审核通过，三条路都汇 Worker publishToCatalog）：
  一律 BIZHIXIA2。建议新条目 package 与 package2 都指香港 wallpapers2 直链
  （旧版下到也解不开新图，但旧 213 张双轨不受影响）。

## 香港服务器
- 新包：`/var/www/win97/wallpapers2/*.tendies`（nginx 对 .tendies 全走鉴权，
  宽限开时旧 App UA 放行，浏览器/爬虫无钥匙 401）。
- 备份（私有，不在网站根）：`/root/win97-backup-20261229/{old,plain}/` 旧包+明文、
  `manifest-bizhixia2.json`（每张 sha256/大小）、`catalog-before-bizhixia2.json`。
- 明文绝不进公开仓库；仓库备份只放 catalog/manifest/回滚说明，旧包本就在仓库。

## 回滚
1. 目录：把备份 catalog-before-bizhixia2.json 盖回香港两处 catalog.json 并推仓库，
   updatedAt 抬到比现值大；App 自动回到旧包。
2. 包：旧包在香港 gh 路径和仓库 wallpapers/ 都没动过，不用恢复。
3. 钥匙：Worker 机密 DECRYPT_KEY 删掉即停发新钥匙（已发的收不回）。
4. 仓库转私有后回滚公开：GitHub 仓库 Settings 改回 public 即可（文件没删）。

## 转私有前置（哥哥定：做好后转私有、只走香港、去旧镜像）
- [ ] 香港全量：213 旧包+213 新包+封面+预览+catalog+version 齐（脚本补下载核对）
- [ ] 备份齐：上面私有备份 + 本地 manifest
- [ ] version.json mirrors 只留香港线（旧版 App 刷新配置后只走香港，宽限放行）
- [ ] Worker 上传在私有仓库仍能写（GH_TOKEN 权限不变，私有照样能写）
- [ ] 转私有后验：raw/jsDelivr 无钥匙拉不到、香港带钥匙/旧 UA 能拉、投稿审核能进目录

## 配置灵活化（哥哥 2026-12-29 定：改线不用编 App）
- version.json 新增 `catalog` 节（已推 win97 仓库 1110c12 + 同步香港三处）：
  `routes` 目录地址顺序、`packageBase` 旧包地址、`package2Base` 新包地址、
  `enc:"BIZHIXIA2"`、`keyVersion:2`、`keyEndpoint:"/decrypt-key"`（拼 api 线）、
  `adminRepo{owner,repo,branch,apiBase}`。mirrors 只剩香港线。
- App 读法：查更新拉 version.json 时把 catalog 节存本地；目录/包/钥匙规则
  全按配置走，配置拉不到用内置香港兜底。以后换域名/加线/轮换钥匙版本
  只改服务器配置，不用发新版。
- 管理号第二线：只有管理员登入且本机钥匙串有 GitHub 钥匙时，香港线拉不到
  才用 `adminRepo.apiBase + 路径`（Contents 接口，头
  `Authorization: Bearer <钥匙串里的钥匙>`、`Accept: application/vnd.github.raw`）
  拉私有仓库的 catalog.json/wallpapers 包。普通用户没这把钥匙，
  只有香港线，配置里也不下发任何钥匙值。
