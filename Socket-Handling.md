
### Win32 (Winsock2.h)
| Function    | Error -> Lookup | Return Type |
| ----------- | --------------- | ---------- |
| [socket()](https://docs.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-socket)| INVALID_SOCKET -> WSAGetLastError() | SOCKET (size_t) |
| [accept()](https://docs.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-accept)| INVALID_SOCKET -> WSAGetLastError() | SOCKET (size_t) |
| [getsockname()](https://docs.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-getsockname) | SOCKET_ERROR (-1) -> WSAGetLastError() | int |
| [connect()](https://docs.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-connect) | SOCKET_ERROR (-1) -> WSAGetLastError() | int |


/usr/x86_64-w64-mingw32/include/psdk_inc/_socket_types.h
```c
#if defined(_WIN64)
typedef unsigned __int64 UINT_PTR;
#else 
typedef unsigned int UINT_PTR;
#endif 
typedef UINT_PTR	SOCKET;
#define SOCKET_ERROR   (-1)
#define INVALID_SOCKET (SOCKET)(~0)
```

### Linux/Unix
| Function    | Error -> Lookup | Return Type |
| ----------- | --------------- | ---------- |
| [socket()](https://man7.org/linux/man-pages/man2/socket.2.html)| -1 -> errno | int |
| [accept()](https://man7.org/linux/man-pages/man2/accept.2.html)| -1 -> errno | int |
| [getsockname()](https://man7.org/linux/man-pages/man2/getsockname.2.html) | -1 -> errno | int |
| [connect()](https://man7.org/linux/man-pages/man2/connect.2.html) | -1 -> errno | int |