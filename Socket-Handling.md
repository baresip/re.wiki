
### Win32 (Winsock2.h)
| Function    | Error          | Return Type |
| ----------- | -------------- | ---------- |
| [socket()](https://docs.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-socket)| INVALID_SOCKET | SOCKET |
| [getsockname()](https://docs.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-getsockname) | SOCKET_ERROR | int |

```c
#define SOCKET_ERROR   (-1)
#define INVALID_SOCKET (SOCKET)(~0)
```