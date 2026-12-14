<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/lang-中文-blue.svg" alt="中文"></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/lang-English-red.svg" alt="English"></a>
</p>

<h1 align="center">sforce-api-sdk</h1>

<p align="center">
  Salesforce REST API SDK for Java 17+
</p>

<p align="center">
  精简、实用的 Salesforce REST API Java SDK，支持 CRUD、批量操作、SOQL/SOSL 查询、Bulk API、文件操作等
</p>

---

## 特性

- **SObject CRUD** — create / get / update / delete / upsert
- **批量操作** — composite API 批量创建、更新、删除
- **SOQL + SOSL** — 查询、自动分页、计数、搜索
- **Bulk API 2.0** — 大数据导入导出
- **SOQL Builder** — Lambda 类型安全查询构造器
- **文件操作** — Chatter 上传、ContentDocument 下载
- **Composite API** — 单次请求执行多个操作
- **自定义对象** — 自动 namespace 解析（`__c`/`__e`）
- **Debug 模式** — 请求/响应日志，token 自动脱敏
- **Spring Boot 自动配置**

## 快速开始

### Maven

```xml
<dependency>
    <groupId>io.github.phper666</groupId>
    <artifactId>sforce-api-core</artifactId>
    <version>0.0.8</version>
</dependency>
```

### 基础用法

```java
import io.github.phper666.sforce.api.sdk.SforceApi;
import io.github.phper666.sforce.api.sdk.config.SdkConfig;
import io.github.phper666.sforce.api.sdk.config.AuthFlow;

var config = new SdkConfig()
    .setAuthFlow(AuthFlow.CLIENT_CREDENTIAL)
    .setClientId("your_client_id")
    .setClientSecret("your_client_secret")
    .setLoginEndpoint("https://login.salesforce.com");

var api = new SforceApi(config);

// 创建
var created = api.create("Account", Map.of("Name", "Acme"));
String id = created.getId();

// 读取
Account acc = api.get("Account", id, Account.class);

// 更新
api.update("Account", id, Map.of("Name", "Acme Updated"));

// 删除
api.delete("Account", id);

// 按 External ID 创建或更新
api.upsert("Account", "External_Id__c", "ext-001", Map.of("Name", "Acme"));

// 按 External ID 读取
Account byExt = api.getByExternalId("Account", "External_Id__c", "ext-001", Account.class);

// 通用信息
String token = api.getAccessToken();
String endpoint = api.getApiEndpoint();
UserInfo user = api.getUserInfo(UserInfo.class);
```

## 认证方式

SDK 内置 4 种 OAuth 2.0 认证流程。

### Password Flow

```java
var config = new SdkConfig()
    .setAuthFlow(AuthFlow.PASSWORD)
    .setUsername("user@example.com")
    .setPassword("password")
    .setClientId("client_id")
    .setClientSecret("client_secret");
```

### Client Credentials Flow

```java
var config = new SdkConfig()
    .setAuthFlow(AuthFlow.CLIENT_CREDENTIAL)
    .setClientId("client_id")
    .setClientSecret("client_secret")
    .setLoginEndpoint("https://login.salesforce.com");
```

### Authorization Code Flow

```java
var config = new SdkConfig()
    .setAuthFlow(AuthFlow.AUTHORIZATION_CODE)
    .setAuthorizationCode("code_from_callback")
    .setRedirectUri("https://localhost/callback")
    .setClientId("client_id")
    .setClientSecret("client_secret");
```

### Access Token Flow

```java
var config = new SdkConfig()
    .setAuthFlow(AuthFlow.ACCESS_TOKEN)
    .setAccessToken("00D...")
    .setLoginEndpoint("https://mydomain.my.salesforce.com");
```

## Token 缓存与过期刷新

SDK 自动缓存访问令牌，应用层无需额外缓存。

- **实例缓存**：`SforceApiManager` / `SforceApiFactory` 按 `appName:domain` 缓存 `SforceApi` 实例，token 随实例复用，不重复登录。请通过工厂/管理器获取实例，避免每次 `new SforceApi(config)` 触发重新登录。
- **过期自动刷新**：登录响应中的 `expires_in` 会被记录，token 过期前 60 秒视为过期，下一次请求前自动调用 `refresh()` 换取新 token。
- **401 兜底**：若服务端返回 401（token 已被吊销），会自动刷新并重试一次。

> 注意：`AuthorizationCodeAuthenticator.refresh()` 目前为空实现，authorization code 流程的 token 过期后无法自动刷新，仅适合短期使用。

### 拦截器与请求统计

自定义 `OkHttpClient`（含拦截器）对**所有**请求生效，包括认证请求（`/services/oauth2/token`）。如需统计业务 API 调用量，请在拦截器中过滤认证端点：

```java
public Response intercept(Chain chain) throws IOException {
    Request request = chain.request();
    // 只统计业务 API 请求，排除 token 端点
    if (!request.url().encodedPath().contains("/services/oauth2/token")) {
        requestCounter.incrementAndGet();
    }
    return chain.proceed(request);
}
```

## 子 API 访问

```java
api.sobject()     // SObject CRUD、批量、Describe
api.query()       // SOQL / SOSL / Tooling API
api.composite()   // Composite API
api.bulk()        // Bulk API 2.0
api.file()        // 文件上传/下载
api.customCode()  // Apex REST / Invocable Actions
```

## SforceApi 便捷方法

`SforceApi` 在子 API 之上提供了一层快捷入口，并自动完成自定义对象 namespace 解析。

```java
// CRUD
CreateObjectResponse created = api.create("Account", accountData);
Account acc = api.get("Account", id, Account.class);
api.update("Account", id, accountData);
api.delete("Account", id);

// 带请求头的重载
created = api.create("Account", accountData, Map.of("Sforce-Auto-Assign", "FALSE"));
api.update("Account", id, accountData, Map.of("Sforce-Auto-Assign", "FALSE"));

// External ID
created = api.upsert("Account", "External_Id__c", "ext-001", accountData);
Account byExt = api.getByExternalId("Account", "External_Id__c", "ext-001", Account.class);

// 批量读取（自动按 2000 分组）
List<Account> list = api.batchGet("Account", ids, List.of("Id", "Name"), Account.class);

// 对象描述
ObjectDescribeResponse describe = api.describe("Account");

// 会话信息
String token = api.getAccessToken();
String endpoint = api.getApiEndpoint();
UserInfo user = api.getUserInfo(UserInfo.class);
```

## SobjectApi

通过 `api.sobject()` 访问，提供最完整的 SObject 操作能力。

### SObject CRUD

```java
var sobject = api.sobject();

CreateObjectResponse created = sobject.createSObject("Account", Map.of("Name", "Acme"));
String id = created.getId();

Account acc = sobject.getSObject("Account", id, Account.class);

Map<String, Object> asMap = sobject.getSObjectAsMap("Account", id);

sobject.updateSObject("Account", id, Map.of("Name", "Acme Updated"));
sobject.deleteSObject("Account", id);

// 按 External ID 创建或更新
CreateOrUpdateObjectResponse upserted = sobject.createOrUpdateSObject(
    "Account", "External_Id__c", "ext-001", Map.of("Name", "Acme"));

Account byExt = sobject.getSObjectByExternalId(
    "Account", "External_Id__c", "ext-001", Account.class);
```

### 自定义对象

自定义对象后缀 `__c` 会被自动拼接 namespace（例如 `MyObj__c` → `myns__MyObj__c`）。

```java
String cId = sobject.createCObject("MyObj__c", Map.of("Name", "Value"));

MyObj obj = sobject.getCObject("MyObj__c", cId, MyObj.class);

sobject.updateCObject("MyObj__c", cId, Map.of("Name", "Updated"));
sobject.deleteCObject("MyObj__c", cId);

CreateOrUpdateObjectResponse r = sobject.createOrUpdateCObject(
    "MyObj__c", "Ext__c", "ext-001", Map.of("Name", "Value"));

MyObj byExt = sobject.getCObjectByExternalId(
    "MyObj__c", "Ext__c", "ext-001", MyObj.class);
```

> **命名空间自动检测**：如果传入的对象名已包含命名空间前缀（如 `otherns__MyObj__c`），SDK 会自动识别并跳过全局配置，不会重复追加前缀。详见[命名空间](#命名空间)。

### 批量操作

```java
import io.github.phper666.sforce.api.sdk.model.CompositeBodyObject;
import io.github.phper666.sforce.api.sdk.model.CompositeObject;

// 批量创建
var create1 = new CompositeBodyObject();
create1.setObjectType("Account");
create1.setBody(Map.of("Name", "A"));

List<CreateObjectResponse> created = sobject.batchCreateSObjects(List.of(create1));

// 批量创建或更新（按 External ID，最大 200 条/批）
// 方式 1：传入 CompositeObject 子类
public class AccountRecord extends CompositeObject {
    public String Name;
    public String External_Id__c;
}

var upsert1 = new AccountRecord();
upsert1.setObjectType("Account");
upsert1.Name = "A";
upsert1.External_Id__c = "ext-001";

List<CreateOrUpdateObjectResponse> upserted = sobject.batchCreateOrUpdateSObjects(
    "Account", "External_Id__c", List.of(upsert1));

// 方式 2：传入 Map（key 为 External ID 值，value 为记录字段）
Map<String, CreateOrUpdateObjectResponse> upsertedByMap = sobject.batchCreateOrUpdateSObjects(
    "Account", "External_Id__c",
    Map.of(
        "ext-001", Map.of("Name", "A"),
        "ext-002", Map.of("Name", "B")));

// 批量更新自定义对象
var update1 = new CompositeBodyObject();
update1.setObjectType("myns__MyObj__c");
update1.setBody(Map.of("Id", "a0B...", "Name", "Updated"));

List<UpdateObjectResponse> updated = sobject.batchUpdateCObjects(List.of(update1));

// 批量读取（自动按 2000 分组）
List<Account> accounts = sobject.batchGetSObjects(
    "Account", List.of("001...", "001..."), List.of("Id", "Name"), Account.class);

// 批量删除（最多 200 条）
List<DeleteObjectResponse> deleted = sobject.batchDeleteObjects(
    List.of("001...", "001..."), false);
```

### 对象描述

```java
// 原始 JSON
String json = sobject.describeObject("Account");

// 反序列化为对象
ObjectDescribeResponse describe = sobject.getSObjectDescribe("Account");

// 自定义对象描述
ObjectDescribeResponse custom = sobject.getCObjectDescribe("MyObj__c");
```

### 列出对象与批量描述

```java
// 列出当前用户有权限访问的所有对象
List<SObjectMetadata> objects = sobject.listObjects();

// 客户端分页
PageQueryResponse<SObjectMetadata> page = sobject.listObjects(1, 10);

// 批量描述多个对象（每次 Composite 最多 25 个）
List<ObjectDescribeResponse> describes = sobject.describeObjects(
    List.of("Account", "Contact", "Opportunity"));
```

### Platform Event Schema

```java
String schema = sobject.getPlatformEventSchema("MyEvent__e");
```

### 关系查询与更新

```java
// 查询 Account 下的 Contacts
PageQueryResponse<Contact> contacts = sobject.getSObjectsByRelationship(
    "Account", accountId, "Contacts", Contact.class);

// 通过关系字段更新
sobject.updateSObjectByRelationship(
    "Account", accountId, "Owner", Map.of("OwnerId", newOwnerId));
```

## 命名空间

命名空间（Namespace）仅适用于**自定义对象**（`__c`）和**平台事件**（`__e`）。标准对象（`Account`、`Contact` 等）没有命名空间。

### 对象名

全局命名空间通过 `SdkConfig.setCustomObjectNamespace()` 配置。SDK 会自动检测传入的名称是否已包含命名空间：

| 传入名称 | 全局命名空间 | 实际请求 |
|:---|:---:|:---|
| `MyObj__c` | `myns` | `myns__MyObj__c` — 追加全局前缀 |
| `otherns__MyObj__c` | `myns` | `otherns__MyObj__c` — **已有前缀，跳过** |
| `Account` | `myns` | `Account` — 标准对象，透传 |

### 字段名

插入/更新数据时，**自定义字段名也需要 namespace 前缀**。规则：

| 字段 | 来源 | 是否需要 namespace |
|:---|:---|:---:|
| `Name`, `Id`, `OwnerId` | 系统标准字段 | ❌ 不需要 |
| `LocalField__c` | 本地 org 自己创建 | ❌ 不需要 |
| `myns__PackageField__c` | managed package 定义 | ✅ 需要 |

DTO 类通过 `@AppendCustomNamespace` + `@SerializedName` 控制。namespace 前缀**从全局 `SdkConfig.setCustomObjectNamespace()` 读取**，和对象名走同一个配置：

```java
@AppendCustomNamespace                // ← 启用字段 namespace 自动拼接
public class OrderDTO {
    // 标准字段 — 不处理，由调用方自行赋值
    private String Name;

    // Package 字段 — 自动拼接全局 namespace
    @SerializedName("PackageField__c") // → 序列化为 myns__PackageField__c
    private String packageField;

    // 其他 package 的字段 — 已含前缀，自动跳过
    @SerializedName("otherns__Field__c") // → otherns__Field__c，不重复追加
    private String otherNsField;

    // 本地自定义字段 — 不加 @SerializedName 则不参与自动序列化
    private String localPickup__c;
}
```

> `@AppendCustomNamespace` 只影响带 `@SerializedName` 且以 `__c`/`__e` 结尾的字段。不加 `@SerializedName` 的字段**不参与自动序列化**，需自己处理。

混合使用示例（全局 namespace = `myns`）：

```java
var data = new OrderDTO();
data.setName("测试单");
data.setPackageField("pkg-value");
data.setOtherNsField("跨命名空间值");
// localPickup__c 不加 @SerializedName，不会序列化，不用赋值

// 传 Order__c → 自动解析为 myns__Order__c
api.create("Order__c", data);
// 实际发送: {"Name":"测试单","myns__PackageField__c":"pkg-value","otherns__Field__c":"跨命名空间值"}
// 解析过程:
//   Order__c          → resolveType → myns__Order__c         (自动拼接)
//   PackageField__c   → @SerializedName + appendNamespace → myns__PackageField__c (自动拼接)
//   otherns__Field__c → @SerializedName + contains("__")  → otherns__Field__c     (已有前缀跳过)
//   Name              → 无 @SerializedName → 不参与自动序列化
```

## QueryApi

通过 `api.query()` 访问，支持 SOQL、SOSL 与 Tooling API。

### SOQL

```java
var query = api.query();

// 单次查询
PageQueryResponse<Account> page = query.soqlQuery(
    "SELECT Id, Name FROM Account WHERE Name = 'Acme'", Account.class);

// 自动翻页，返回全部记录
PageQueryResponse<Account> all = query.soqlQueryAll(
    "SELECT Id, Name FROM Account", Account.class);

// 计数
int count = query.soqlQueryCount("SELECT Id FROM Account");

// 手动翻页
PageQueryResponse<Account> next = query.soqlQueryNext(
    page.getNextRecordsUrl(), Account.class);
```

### SOSL

```java
// 普通 SOSL
SOSLQueryResponse result = query.soslQuery(
    "FIND {Acme} IN ALL FIELDS RETURNING Account(Id, Name)");

// 参数化搜索（GET）
SOSLQueryResponse result2 = query.soslQueryWithParameter("q=Acme");

// 参数化搜索（POST）
var body = new ParameterizedSearchRequestBody(
    "Acme", null, null, null, null, null, null,
    null, null, null, null, null, null, true, null, null);
SOSLQueryResponse result3 = query.soslQueryWithParameter(body);
```

### Tooling API

```java
PageQueryResponse<ApexClass> tooling = query.toolingApiSoqlQuery(
    "SELECT Id, Name FROM ApexClass", ApexClass.class);
```

## CompositeApi

通过 `api.composite()` 访问，单次请求最多 25 个子请求。

```java
var req = new CompositeRequest();
req.setMethod("GET");
req.setUrl("/services/data/v62.0/sobjects/Account/001...");
req.setReferenceId("account-001");

var body = new CompositeRequestBody();
body.setAllOrNone(false);
body.setCollateSubrequests(true);
body.setCompositeRequest(List.of(req));

CompositeResponseBody resp = api.composite().compositeRequest(body);
resp.getCompositeResponse().forEach(cr -> {
    System.out.println(cr.getReferenceId() + " -> " + cr.getHttpStatusCode());
});
```

## BulkApi

通过 `api.bulk()` 访问，实现 Bulk API 2.0 大数据导入导出。

```java
import io.github.phper666.sforce.api.sdk.BulkApi;
import io.github.phper666.sforce.api.sdk.model.BulkApiCreateJobRequest;
import io.github.phper666.sforce.api.sdk.config.SdkTypes.TimeoutSettings;

var request = new BulkApiCreateJobRequest()
    .setObject("Account")
    .setOperation(BulkApi.JobOperation.INSERT)
    .setColumnDelimiter(BulkApi.ColumnDelimiter.COMMA)
    .setLineEnding(BulkApi.LineEnding.LF);

File csv = new File("accounts.csv");
TimeoutSettings timeout = new TimeoutSettings();

// 创建任务并上传 CSV
BulkApiJobDetailResponse job = api.bulk().createBulkApiJob(request, csv, timeout);

// 查询任务状态
BulkApiJobDetailResponse detail = api.bulk().getBulkApiJob(job.getId(), timeout);

// 下载结果
api.bulk().downloadBulkApiJobResult(
    job.getId(), BulkApi.JobResultType.SUCCESSFUL_RESULT, new File("success.csv"), timeout);

api.bulk().downloadBulkApiJobResult(
    job.getId(), BulkApi.JobResultType.FAILED_RESULT, new File("failed.csv"), timeout);

api.bulk().downloadBulkApiJobResult(
    job.getId(), BulkApi.JobResultType.UNPROCESSED_RESULT, new File("unprocessed.csv"), timeout);
```

### Bulk 查询（Query Job）

异步查询大数据量（官方建议超过 2,000 条用 Bulk）。流程：创建 job → 等待完成 → 读取结果。

```java
import io.github.phper666.sforce.api.sdk.model.BulkApiQueryJobRequest;
import io.github.phper666.sforce.api.sdk.model.BulkApiQueryJobResponse;

// 1. 创建查询 job
var queryRequest = new BulkApiQueryJobRequest()
    .setObject("Account")
    .setQuery("SELECT Id, Name FROM Account WHERE CreatedDate > 2024-01-01")
    .setOperation(BulkApi.JobOperation.QUERY);  // 默认 QUERY；QUERY_ALL 额外包含已删除/归档记录

BulkApiQueryJobResponse job = api.bulk().createBulkQueryJob(queryRequest, timeout);

// 2. 等待完成（可配轮询间隔与超时；job 失败或等待超时抛 IllegalStateException）
BulkApiQueryJobResponse done = api.bulk().waitForJobComplete(
    job.getId(), 3000L, 30 * 60 * 1000L, timeout);
System.out.println("rows=" + done.getNumberRecordsProcessed());
```

**读取结果（按场景选一种）**

| 方式 | 方法 | 特点 |
| --- | --- | --- |
| 下载 CSV 文件 | `downloadBulkQueryJobResult(jobId, file, maxRecords, timeout)` | 按 `Sforce-Locator` 分页、流式写盘，内存恒定 |
| 并行下载（v58.0+） | `downloadBulkQueryJobResultParallel(jobId, file, concurrency, timeout)` | 服务端预分段 + 并发下载（默认并发 5），下载更快；请求数不变 |
| 逐页回调（内存） | `forEachResultPage(jobId, maxRecords, page -> {...}, timeout)` | 每页一个 `List<JsonObject>`，不落盘 |
| 逐行回调（内存） | `forEachResultRow(jobId, maxRecords, row -> {...}, timeout)` | 逐条处理，不落盘、内存恒定 |
| 惰性迭代器 | `queryResultIterator(jobId, maxRecords, timeout)` | 按需拉页，一次只持有一页；配合 try-with-resources |
| 并行逐页（内存） | `forEachResultPageParallel(jobId, concurrency, page -> {...}, timeout)` | 并发拉段、按序交付页，不落盘 |

```java
// 逐行处理（适合边读边入库/统计，不落盘）
api.bulk().forEachResultRow(job.getId(), 10000, row -> {
    String id = row.get("Id").getAsString();
    // ... 处理每行
}, timeout);

// 下载到 CSV（多页自动拼接，重复表头自动去重）
api.bulk().downloadBulkQueryJobResult(job.getId(), new File("accounts.csv"), 10000, timeout);

// 并行下载（同一次 job 结果，多段并发拉取，v58.0+）
api.bulk().downloadBulkQueryJobResultParallel(
    job.getId(), new File("accounts.csv"), 5, timeout);

// 惰性迭代（内存只保留一页）
try (BulkApi.QueryResultIterator it =
         api.bulk().queryResultIterator(job.getId(), 10000, timeout)) {
    while (it.hasNext()) {
        List<JsonObject> page = it.next();
        // ... 处理一页
    }
}
```

**批量并行查询**

```java
// 一次跑多条查询，每条产出独立文件；返回按输入顺序排列的结果列表
List<QueryJobResult> results = api.bulk().runQueryJobs(
    List.of("SELECT Id FROM Contact LIMIT 100",
            "SELECT Id FROM Contact LIMIT 100"),  // 重复查询各自独立
    "Contact",
    new File("/tmp/out"),
    4,         // 并发数（null = 4）
    10000,     // 每页记录数（null = 服务端默认）
    timeout);

for (QueryJobResult r : results) {
    System.out.println(r.query() + " → " + r.resultFile() + " (job " + r.jobId() + ")");
    api.bulk().deleteBulkQueryJob(r.jobId(), timeout);  // 可显式清理 job
}
```

> 提示：查询 job 创建后结果保留 7 天；不再需要时用 `deleteBulkQueryJob(jobId, timeout)` 清理。

### 相关枚举

| 枚举 | 说明 |
| --- | --- |
| `BulkApi.JobOperation` | `INSERT` / `DELETE` / `HARD_DELETE` / `UPDATE` / `UPSERT` / `QUERY` / `QUERY_ALL` |
| `BulkApi.JobResultType` | `SUCCESSFUL_RESULT` / `FAILED_RESULT` / `UNPROCESSED_RESULT` |
| `BulkApi.ColumnDelimiter` | `BACKQUOTE` / `CARET` / `COMMA` / `PIPE` / `SEMICOLON` / `TAB` |
| `BulkApi.LineEnding` | `LF` / `CRLF` |
| `BulkApi.JobState` | `OPEN` / `UPLOAD_COMPLETE` / `IN_PROGRESS` / `ABORTED` / `JOB_COMPLETE` / `FAILED` |

## FileApi

通过 `api.file()` 访问，支持 Chatter 文件与 ContentDocument 下载。

```java
import io.github.phper666.sforce.api.sdk.model.DownloadContentDocumentRequest;
import io.github.phper666.sforce.api.sdk.config.SdkTypes.TimeoutSettings;

// 上传 Chatter 文件
String fileId = api.file().uploadChatterFile(new File("report.pdf"));
String fileId2 = api.file().uploadChatterFile(new File("report.pdf"), new TimeoutSettings());

// 生成 Chatter 文件下载直链
String downloadUrl = api.file().generateChatterFileDownloadUrl(fileId);

// 下载 ContentDocument（按前缀/后缀生成临时文件）
File doc = api.file().downloadContentDocument(
    new DownloadContentDocumentRequest("069...", "/tmp", "doc", ".pdf"));

File doc2 = api.file().downloadContentDocument(
    new DownloadContentDocumentRequest("069...", "/tmp", "doc", ".pdf"),
    new TimeoutSettings());

// 下载 ContentDocument 并按响应头命名
File named = api.file().downloadContentDocumentFile("069...");
File named2 = api.file().downloadContentDocumentFile("069...", new TimeoutSettings());
```

## CustomCodeApi

通过 `api.customCode()` 访问，支持 Apex REST、Invocable Actions 与 Quick Action。

### Apex REST

```java
import io.github.phper666.sforce.api.sdk.config.SdkTypes.HttpMethod;

String result = api.customCode().runApex(
    "/services/apexrest/myService", HttpMethod.POST, Map.of("key", "value"));
```

### Invocable Actions

```java
// 调用 Action
String resp = api.customCode().invokeInvocableActions(
    "/services/data/v62.0/actions/standard/emailSimple",
    Map.of("inputs", List.of(Map.of("emailAddresses", "a@b.com"))));

// 获取 Action Schema
String schema = api.customCode().getInvocableActionSchema(
    "/services/data/v62.0/actions/standard/emailSimple");

// 列出标准 Action
ListInvocableActionResult standard = api.customCode().listStandardInvocableActions();

// 列出自定义 Action
ListInvocableActionResult custom = api.customCode().listCustomInvocableActions(
    CustomCodeApi.CustomActionType.FLOW);
// 可选类型：FLOW / APEX / GENERATE_PROMPT_RESPONSE
```

### Quick Action

```java
String quick = api.customCode().getQuickAction("Account", "Account.MyQuickAction");
```

## SOQL Builder

`SoqlBuilder<T>` 通过方法引用构造类型安全的 SOQL，自动解析字段名与 namespace。

```java
import io.github.phper666.sforce.api.sdk.builder.SoqlBuilder;

String soql = new SoqlBuilder<Account>()
    .select(Account::getId, Account::getName)
    .eq(Account::getName, "Acme")
    .gt(Account::getAnnualRevenue, 100000)
    .orderByDesc(Account::getCreatedDate)
    .limit(100)
    .build();

// 输出：SELECT Id, Name FROM Account
//       WHERE Name = 'Acme' AND AnnualRevenue > 100000
//       ORDER BY CreatedDate DESC LIMIT 100
```

### 更多条件示例

```java
String soql = new SoqlBuilder<Contact>()
    .select(Contact::getId, Contact::getEmail)
    .eq(Contact::getFirstName, "John")
    .or(o -> o.eq(Contact::getLastName, "Doe")
              .isNotNull(Contact::getEmail))
    .orderByAsc(Contact::getLastName)
    .offset(0)
    .limit(50)
    .build();
```

### 聚合与字段函数

```java
String count = new SoqlBuilder<Account>()
    .selectCount(Account::getId, "cnt", false)
    .ge(Account::getCreatedDate, "2024-01-01")
    .build();

String all = new SoqlBuilder<Account>()
    .selectFieldAll()
    .limit(10)
    .build();
```

## Spring Boot 自动配置

### 依赖

```xml
<dependency>
    <groupId>io.github.phper666</groupId>
    <artifactId>sforce-api-spring-boot-starter</artifactId>
    <version>0.0.8</version>
</dependency>
```

### 配置

```yaml
sforce:
  api:
    custom-object-namespace: myns    # 可选
    connected-apps:
      main:
        consumer-key: xxx
        consumer-secret: xxx
        login-endpoint: https://login.salesforce.com
        debug: true
        debug-log-body: true
```

### 注入使用

```java
import io.github.phper666.sforce.api.sdk.autoconfigure.SforceApiFactory;
import io.github.phper666.sforce.api.sdk.SforceApi;

@Service
public class MyService {
    private final SforceApi api;

    public MyService(SforceApiFactory factory) {
        this.api = factory.getForceClient("main");
    }

    public void sync() {
        api.create("Contact", Map.of("LastName", "Li"));
    }
}
```

### 多应用支持

```java
SforceApi main = factory.getForceClient("main");
SforceApi sandbox = factory.getForceClient("sandbox");
SforceApi sandboxWithDomain = factory.getForceClient("sandbox", "https://test.salesforce.com");
```

## Debug 模式

```yaml
sforce:
  api:
    debug: true
    debug-log-body: true
    debug-body-max-size: 4096
```

DEBUG 级别输出 URL、状态码、耗时；TRACE 级别输出 body。Authorization header 自动脱敏为 `Bearer ***`。

## 升级说明

### 升级到 0.0.12

0.0.12 收窄了 `sforce-api-core` 的传递依赖，并清除了影响下游的 18 条依赖漏洞（`spring-boot` / `spring-core` / `spring-expression` / `logback` / `commons-lang3` / `log4j-api` 等）。

**需要先自查一件事**：如果你的项目没有显式声明，却直接使用了本 SDK 带进来的依赖，升级后编译会失败。

```bash
# 1) 是否用到了已被移除的传递依赖
mvn dependency:tree -Dincludes=com.google.guava:*,org.apache.httpcomponents:*,commons-logging:*

# 2) 源码里是否有对应 import
grep -rn "import com.google.guava\|import org.apache.http\|import org.apache.commons.logging" src/
```

两条都命中、且你的 pom 里没有对应声明 → 自行补上：

| 已移除的传递依赖 | 原版本 | 建议 |
|---|---|---|
| `com.google.guava:guava` | 33.3.1-jre | 按需要的版本自行声明 |
| `org.apache.httpcomponents:httpclient` | 4.5.14（4.x 已 EOL） | 迁移到 httpclient5 或 okhttp |
| `commons-logging:commons-logging` | 1.2 | 改用 `slf4j-api` |
| `ch.qos.logback:logback-classic` | 1.5.12（改为 test 作用域） | 见下 |

**另外三项行为变化**（都不影响已编译的调用代码）：

| 变化 | 影响 | 处理 |
|---|---|---|
| `logback-classic` 在 core 中改为 `test` 作用域 | 下游不再自动获得日志后端，启动时可能出现 slf4j 的 "No providers were found" 提示 | 自行引入任意 SLF4J 后端（logback / log4j2 / JUL 适配） |
| `starter` 传递 `spring-boot 3.5.16` | 若项目锁定在 3.4.x，会被解析到 3.5.16 | 在自身 `dependencyManagement` 中覆盖 Spring Boot 版本 |
| `commons-codec` 1.11 → 1.17.1、`commons-lang3` 3.17.0 → 3.22.0 | 包名与公开 API 不变 | 无需处理 |

**不受影响的场景**：只调用 `SforceApi` 及其子 API（`sobject()` / `query()` / `bulk()` 等）的项目。0.0.12 的公共 API 与 0.0.11 逐类一致（已用 `javap` 全量比对），二进制兼容，无需改代码。

**关于 Boot 3.5.16**：`starter` 声明的 Boot 版本只是传递依赖，遵循 Maven 的 `dependencyManagement` 优先级 —— 只要下游 import 了 `spring-boot-dependencies` BOM，就会使用自己的版本。

### 升级到 0.0.11

0.0.11 修复了 `sobject()` / `query()` / `composite()` / `file()` / `customCode()` 五个子 API 的可见性 —— 此前它们是包级私有，包外代码无法调用其任何方法（编译报 `是在不可访问的类或接口中定义的`）。如果你在使用 0.0.10 或更早版本，且只能用到 `bulk()`，升级到 0.0.11+ 即可解锁其余子 API。

## 发布

GitHub Actions 自动发布。触发方式：

1. 仓库 → **Actions** → **Release** → **Run workflow**
2. 选择版本号类型：`patch` / `minor` / `major`
3. CI 自动：发布到 Maven Central → 创建 Release → 更新 main 分支版本号

详见 [`.github/workflows/release.yml`](.github/workflows/release.yml)。

## 环境要求

- Java 17+
- core 模块无 Spring 依赖

## License

MIT
