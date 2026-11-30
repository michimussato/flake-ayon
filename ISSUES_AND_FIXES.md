<!-- TOC -->
* [Known Issues](#known-issues)
  * [Version Control](#version-control)
    * [Error](#error)
    * [Fix](#fix)
<!-- TOC -->

---

# Known Issues

## Version Control

### Error

```
ERROR:aiohttp.server:Error handling request from ::1
Traceback (most recent call last):
  File "/data/share/tools/AYON-1.6.3-linux-rocky9/dependencies/aiohttp/web_protocol.py", line 510, in _handle_request
    resp = await request_handler(request)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/data/share/tools/AYON-1.6.3-linux-rocky9/dependencies/aiohttp/web_app.py", line 569, in _handle
    return await handler(request)
           ^^^^^^^^^^^^^^^^^^^^^^
  File "/data/share/tools/AYON-deps/addons/core_1.9.12/ayon_core/tools/tray/webserver/base_routes.py", line 46, in dispatch
    return await method(**{
           ^^^^^^^^^^^^^^^^
  File "/data/share/tools/AYON-deps/addons/version_control_0.1.0/version_control/backends/perforce/rest_routes.py", line 43, in post
    result = api.login(content["host"], content["port"],
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/data/share/tools/AYON-deps/addons/version_control_0.1.0/version_control/backends/perforce/api/__init__.py", line 957, in login
    conn_manager.p4.connect()
  File "/data/share/tools/AYON-deps/dependency_packages/ayon_2609041250_linux-rocky9.zip/runtime/P4.py", line 814, in connect
    P4API.P4Adapter.connect( self )
P4.P4Exception: [P4.connect()] Connect to server failed; check $P4PORT.
TCP connect to perforce:1666 failed.
Name or service not known
```

```
2026/11/30 11:27:24 DEBUG: http://localhost:64111 "POST /perforce/login HTTP/1.1" 500 55
TRACEBACK: Traceback (most recent call last):
  File "/data/share/tools/AYON-deps/dependency_packages/ayon_2609041250_linux-rocky9.zip/dependencies/pyblish/plugin.py", line 528, in __explicit_process
    runner(*args)
  File "/data/share/tools/AYON-deps/addons/version_control_0.1.0/version_control/plugins/publish/collect_version_control_login.py", line 37, in process
    PerforceRestStub.login(conn_info["host"], conn_info["port"],
  File "/data/share/tools/AYON-deps/addons/version_control_0.1.0/version_control/rest/perforce/rest_stub.py", line 44, in login
    response = PerforceRestStub._wrap_call("login",
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/data/share/tools/AYON-deps/addons/version_control_0.1.0/version_control/rest/perforce/rest_stub.py", line 32, in _wrap_call
    raise RuntimeError(response.text)
RuntimeError: 500 Internal Server Error

Server got itself in trouble
```

### Fix

Disable `Version Control` in Bundle
- ![2026-11-30_11-39.png](media/images/2026-11-30_11-39.png)

---
