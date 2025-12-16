# MotherDuck + DuckDB Node.js Bug Report (Windows)

## Issue Summary

MotherDuck connection causes silent process exit when using DuckDB Node.js bindings on Windows. The same MotherDuck connection works perfectly with the DuckDB CLI.

## Environment

- **OS:** Windows 10.0.26100 (Windows 11)
- **Architecture:** x64
- **Node.js versions tested:** 18.20.5, 22.12.0, 24.12.0
- **DuckDB npm versions tested:** 1.3.2, 1.4.3

## Minimal Reproduction

### test.js

```javascript
const duckdb = require('duckdb');

process.on('uncaughtException', (err) => {
  console.error('Uncaught exception:', err);
});

process.on('unhandledRejection', (err) => {
  console.error('Unhandled rejection:', err);
});

// Keep process alive
const keepAlive = setInterval(() => {}, 1000);

console.log('Creating MotherDuck connection...');
const token = process.env.MOTHERDUCK_TOKEN;

const db = new duckdb.Database('md:?motherduck_token=' + token, (err) => {
  if (err) {
    console.error('DB creation error:', err);
    clearInterval(keepAlive);
    return;
  }
  console.log('DB created successfully');
  
  console.log('Running query...');
  db.all('SELECT 1 as test', (err2, res) => {
    if (err2) {
      console.error('Query error:', err2);
    } else {
      console.log('Query success:', res);
    }
    clearInterval(keepAlive);
  });
});

// Timeout after 30s
setTimeout(() => {
  console.log('TIMEOUT after 30s');
  clearInterval(keepAlive);
  process.exit(1);
}, 30000);
```

### Steps to reproduce

```powershell
mkdir duckdb-test
cd duckdb-test
npm init -y
npm install duckdb

# Set your MotherDuck token
$env:MOTHERDUCK_TOKEN = "your-token-here"

# Run test
node test.js
```

### Actual output

```
Creating MotherDuck connection...
PS C:\temp\duckdb-test>
```

The process exits immediately after "Creating MotherDuck connection..." - no callback is invoked, no error is thrown, and the `setInterval` keepalive doesn't prevent the exit.

### Expected output

Either a successful connection or an error message.

---

## Test Results Summary

### ✅ Local DuckDB works fine

```javascript
const duckdb = require('duckdb');
const db = new duckdb.Database(':memory:');
db.all('SELECT 1 as test', (err, res) => {
  console.log('Result:', res);  // Works: [ { test: 1 } ]
});
```

Output:
```
Test 1: Local DuckDB...
Local success: [ { local_test: 1 } ]
```

### ✅ DuckDB CLI + MotherDuck works fine

```sql
D:\> duckdb.exe
D INSTALL motherduck;
D LOAD motherduck;
D SET motherduck_token = 'token-here';
D ATTACH 'md:';
D SELECT 1;
┌───────┐
│   1   │
├───────┤
│   1   │
└───────┘
```

### ❌ Node.js + MotherDuck fails across all tested versions

| Node.js Version | DuckDB Version | Result |
|-----------------|----------------|--------|
| 18.20.5 | 1.3.2 | Silent exit |
| 18.20.5 | 1.4.3 | Silent exit |
| 22.12.0 | 1.4.3 | Silent exit |
| 24.12.0 | 1.3.2 | Silent exit |
| 24.12.0 | 1.4.3 | Silent exit |

---

## Detailed Investigation Log

### Initial Symptom

Malloy VS Code extension crashes with error:
```
Server process exited with code 3221225477
```

Exit code `3221225477` = `0xC0000005` = ACCESS_VIOLATION (Windows segfault equivalent)

### SSL Certificate Issue (Resolved)

Initial DuckDB CLI testing revealed SSL certificate errors:
```
E0000 00:00:1765863240.812193 ssl_transport_security.cc:1654] Handshake failed with fatal error SSL_ERROR_SSL: error:0A000086:SSL routines::certificate verify failed
```

**Fix applied:** Updated Windows root certificates as Administrator:
```powershell
certutil -generateSSTFromWU roots.sst
certutil -addstore -f Root roots.sst
Remove-Item roots.sst
```

After this fix, DuckDB CLI connected to MotherDuck successfully.

### Node.js SSL Bypass Attempts (Did not resolve)

Tried setting environment variable:
```powershell
[Environment]::SetEnvironmentVariable("NODE_TLS_REJECT_UNAUTHORIZED", "0", "User")
```

Tried connection string option:
```
md:?motherduck_token=TOKEN&motherduck_unsafe_ssl=true
```

Neither resolved the silent exit issue.

### Version Testing

Tested multiple Node.js versions by downloading portable versions:
- Node 18.20.5 LTS
- Node 22.12.0 LTS  
- Node 24.12.0 (Current)

All exhibited the same silent exit behavior.

Tested multiple DuckDB npm package versions:
- duckdb@1.3.2
- duckdb@1.4.3

All exhibited the same silent exit behavior.

### Process Behavior Analysis

The Node.js process:
1. Prints "Creating MotherDuck connection..."
2. Exits immediately (within milliseconds)
3. Does NOT call any callbacks (success or error)
4. Does NOT trigger uncaughtException handler
5. Does NOT trigger unhandledRejection handler
6. Does NOT respect setInterval keepalive
7. Does NOT respect setTimeout

This suggests the native DuckDB bindings are calling `exit()` or crashing in a way that bypasses Node.js error handling.

---

## Impact

This bug prevents using MotherDuck with any Node.js application on Windows, including:
- Malloy VS Code extension
- Any custom Node.js applications using DuckDB + MotherDuck

---

## Root Cause Analysis

The silent exit is caused by **unhandled exceptions in the native async worker thread**. When the DuckDB database constructor is invoked with a MotherDuck connection string, it attempts to load the MotherDuck extension. If an exception occurs during this process that doesn't inherit from `std::exception` or `duckdb::Exception` (such as Windows SEH exceptions like `ACCESS_VIOLATION`), the exception propagates up and **terminates the process without invoking any callbacks**.

The issue is in `src/database.cpp`:

1. `OpenTask::DoWork()` catches `duckdb::Exception` and `std::exception`, but not other exception types
2. `TaskExecuteCallback` has **no exception handling at all** around the `DoWork()` call
3. When an unhandled exception escapes the worker thread, Node.js terminates silently

## Fix

The fix involves adding catch-all exception handling at two levels:

### 1. Add catch-all in `TaskExecuteCallback` (`src/database.cpp`)

```cpp
static void TaskExecuteCallback(napi_env e, void *data) {
    auto holder = (TaskHolder *)data;
    try {
        holder->task->DoWork();
    } catch (const std::exception &ex) {
        holder->async_error = std::string("Unexpected error during async operation: ") + ex.what();
    } catch (...) {
        holder->async_error = "Unknown error during async operation (possible crash in native code)";
    }
}
```

### 2. Update `TaskCompleteCallback` to report async errors (`src/database.cpp`)

```cpp
static void TaskCompleteCallback(napi_env e, napi_status status, void *data) {
    duckdb::unique_ptr<TaskHolder> holder((TaskHolder *)data);
    holder->db->TaskComplete(e);
    if (!holder->async_error.empty()) {
        Napi::Env env(e);
        Napi::HandleScope scope(env);
        auto &callback = holder->task->callback;
        if (!callback.IsEmpty() && !callback.Value().IsUndefined()) {
            callback.Value().MakeCallback(holder->db->Value(), {Utils::CreateError(env, holder->async_error)});
        } else {
            Napi::Error::New(env, holder->async_error).ThrowAsJavaScriptException();
        }
    } else {
        holder->task->DoCallback();
    }
    napi_delete_async_work(e, holder->request);
}
```

### 3. Add error storage to `TaskHolder` (`src/duckdb_node.hpp`)

```cpp
struct TaskHolder {
    duckdb::unique_ptr<Task> task;
    napi_async_work request;
    Database *db;
    std::string async_error; // Store errors from worker thread
};
```

### 4. Add catch-all in `OpenTask::DoWork()` (`src/database.cpp`)

```cpp
void DoWork() override {
    try {
        Get<Database>().database = duckdb::make_uniq<duckdb::DuckDB>(filename, &duckdb_config);
        success = true;
    } catch (const duckdb::Exception &ex) {
        error = duckdb::ErrorData(ex);
    } catch (const std::exception &ex) {
        error = duckdb::ErrorData(ex);
    } catch (...) {
        error = duckdb::ErrorData(duckdb::ExceptionType::INTERNAL,
                                  "Unknown error during database initialization (possible crash in native extension)");
    }
}
```

## Expected Outcome After Fix

Instead of a silent process exit, users will receive an error callback:

```
Creating MotherDuck connection...
DB creation error: Error: Unknown error during database initialization (possible crash in native extension)
```

This allows proper error handling and debugging.

## Workaround

Until this fix is merged, users can use the DuckDB CLI as an alternative for ad-hoc MotherDuck queries.

---

## Related Links

- DuckDB Node.js repository: https://github.com/duckdb/duckdb-node
- MotherDuck: https://motherduck.com
- Malloy VS Code extension: https://github.com/malloydata/malloy-vscode-extension

