The `re` module `aubuf` contains an adaptive jitter buffer (ajb) algorithm that
has to be activated by invoking `aubuf_set_mode(ab, AUBUF_ADAPTIVE)`.

This ajb algorithm increases the number of packets in the buffer during periods
of high network jitter. It reduces the number of packets if the network
condition improves.

## Computing the jitter

The jitter $j$ is computed as moving mean absolute deviation (MAD) of the
time period buffered in `aubuf` $D$. It can be computed iteratively by
 
$j_n = j_{n-1} + (|D - \overline{D}| - j_{n-1})\kappa$,

where $\kappa$ is the weight that influences the speed the jitter changes.

We choose a higher value for the weight $\kappa$ if
$|D - \overline{D}| > j_{n-1}$. Thus the jitter rises fast
if e.g. suddenly a network jitter appears. In contrast when the network
condition improves the jitter value slowly shrinks. The reason for different
rising and falling speed is that we have to react fast to avoid buffer
under-runs, whereas reducing of the latency is not so time-critical.

In the following sections we will describe how the computed jitter is used to
detect situations where the buffered packets should be increased due to a high
jitter. We call this situations **Low** situations. When the jitter shrinks
below some specific value it is a good idea to reduce the buffer to reduce the
audio latency. We call this situations **High** situations. Surely, the
Low/High situations have to be decided somehow.

## Reduce/Increase buffered packets

When a Low situation is detected we increase the number of packets in `aubuf`
by holding back a packet during one call to function `aubuf_read_auframe()`.
While when a High situation is detected we reduce the number of packets by
reading another audio frame. This overwrites one frame. By means of a silence
detection `aubuf` is able to drop frames that are not important for the speech
quality. This reduces the audio latency down to the value before the High
situation.


## Computing a smooth latency

The audio frames that are buffered at a concrete point in time in `aubuf` lead
to a temporary latency value $D$. Let $f_0, ..., f_m$ be the audio frames
currently stored in `aubuf`. Then

$D = t_m - t_0 + D_p$,

where $t_i$ is the timestamp of frame $f_i$ and $D_p$ is the packet time
`ptime`. The packet time is a constant that is specified at the beginning of a
SIP call.

The temporary latency $D$ is discontinuous over time and not
adequate for deciding or detecting Low or High situations. Therefore we again
use a exponential moving average (EMA) to smooth $D$. Let $\kappa$ be an
adequate moving average speed, then the smoothed latency

$l_n = l_{n-1} + (D - l_{n-1})\kappa$.

Low/High situations are decided when the smoothed latency $l_n$ runs out of
some boundaries that are computed from the jitter.