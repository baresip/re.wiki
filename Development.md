# Development
## Include headers
Preferred order:

1. System headers
2. libre headers
3. Local/Custom headers

Example
```c
#include <string.h>
#include <re.h>
#include "custom.h"
```
Within libre itself use the specific headers like `re_types.h` etc.