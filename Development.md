# Development
## Include headers
Preferred order:

1. System/Third party headers
2. libre headers
3. Local/Custom headers

Example
```c
#include <string.h>
#include <re.h>
#include "custom.h"
```
Within libre itself use the specific headers like `re_types.h` etc.

### Conflicting macro definitions

You can `#undef` conflicting definitions before libre header include:

```c
#include <sys/queue.h>
#undef LIST_INIT
#undef LIST_FOREACH
#include <re.h>
```
