The `re` module `aubuf` contains an adaptive jitter buffer (ajb) algorithm that
has to be activated by invoking `aubuf_set_mode(ab, AUBUF_ADAPTIVE)`.

This ajb algorithm increases the number of packets in the buffer during periods
of high network jitter. It reduces the number of packets if the network
condition improves.

## Computing the jitter

The jitter $j$ is computed as consecutive mean absolute deviation (MAD) of the
time period buffered in `aubuf` $D_t$. It can be computed iteratively by
 
$j_n = j_{n-1} + (|D_t - \overline{D_t}| - j_{n-1}$
