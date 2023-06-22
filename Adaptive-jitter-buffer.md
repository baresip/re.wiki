The `re` module `aubuf` contains an adaptive jitter buffer (ajb) algorithm that
has to be activated by invoking `aubuf_set_mode(ab, AUBUF_ADAPTIVE)`.

This ajb algorithm increases the number of packets in the buffer during periods
of high network jitter. It reduces the number of packets if the network
condition improves.

## Computing the jitter

The jitter $j$ is computed as moving mean absolute deviation (MAD) of the
time period buffered in `aubuf` $D$. It can be computed iteratively by
 
$j_n = j_{n-1} + (|D - \overline{D}| - j_{n-1})\kappa$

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

$D = t_m - t_0 + D_p$

where $t_i$ is the timestamp of frame $f_i$ and $D_p$ is the packet time
`ptime`. The packet time is a constant that is specified at the beginning of a
SIP call.

The temporary latency $D$ is discontinuous over time and not
adequate for deciding or detecting Low or High situations. Therefore we again
use a exponential moving average (EMA) to smooth $D$. Let $\kappa$ be an
adequate moving average speed, then the smoothed latency

$l_n = l_{n-1} + (D - l_{n-1})\kappa$.

We use $l_n$ to estimate the average buffer time $\overline{D}$.
Low/High situations are decided when the smoothed latency $l_n$ runs out of
some boundaries that are computed from the jitter.

## Deciding Low/High situations

During each iteration (each `aubuf_write_frame()`) the jitter and the latency
are computed. Additionally we compute the bottom boundary $D_b$ and
the top boundary $D_t$ with

$D_b = max(m . l_n, D_p \frac{2}{3})$

$D_t = max(M . l_n, D_p \frac{1}{3})$

where $ 1 < m < M $.

Finally we have everything for deciding Low and High situations. That is if
$l_n$ moves out of the boundaries

$D_b < l_n < D_t$

then we fire a Low/High.

## Early adjustment of the latency

If we detect a Low/High situation we increase/reduce the number of packets. Now
we immediately increment/decrement the smoothed latency $l_n$ by $D_p$. Thus
early adjustment for a Low situation is

$l_{n+1} = l_n + D_p$

 and for a High situation

$l_{n+1} = l_n - D_p$.

This avoids multiple Low/High detections in a row.

## Silence detection

It is preferable to drop an audio frame only if it contains nearly silence.

## Math symbols vs. C-variables

In order to avoid float computation we use micro seconds to measure the time
differences, the jitter and buffer time. Symbols used in this document are
mapped to the C-variables in `src/aubuf/ajb.c` like this table shows:


Symbol  |Variable
--------|--------
$j_n$   | `jitter`
$D$     | `buftime`
$l_n$   | `avbuftime`
$D_b$   | `bufmin`
$D_t$   | `bufmax`
$D_p$   | `ptime`


## How to test adaptive aubuf

- in aubuf.c set AUBUF_DEBUG to 1
- in ajb.c set DEBUG\_LEVEL to 6
- build and install libre again
- use script `generate_plots.sh`
