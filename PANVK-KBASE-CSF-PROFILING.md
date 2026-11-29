# KBase CSF Submit Profiling

This branch adds opt-in CPU-side profiling to the KBase CSF submit path.

## Enable

Set the process environment variable `PANVK_KBASE_PROFILE=1` before launching the game. Profiling is disabled by default. It is also suppressed when `PANVK_DEBUG=sync` or `PANVK_DEBUG=trace` is active, because those modes introduce waits and tracing overhead that would distort the measurements.

The driver emits one summary line for every 120 normal CSF submit-path calls. Semaphore-only fast-path returns and failed submissions are not included.

## Output fields

- `wait-path`: time spent classifying and handling semaphore waits.
- `CPU-wait`: time spent inside the CPU sync wait call; the summary also reports how many submits used that fallback.
- `CSF-wait`: number of submits whose waits were represented by a CSF wait sequence.
- `BC-refresh`: CPU time spent preparing emulated BC image refresh work.
- `build`: temporary allocations and command-call array construction.
- `flush`: CPU time in the mapped-BO synchronization flush.
- `csf-submit`: time spent in the KBase CSF submit call.
- `post`: freeing the call array, finishing BC refresh bookkeeping, and attaching signal/fence information.
- `total`: total CPU-side time in the profiled submit function.
- `VT`, `FRAG`, `COMPUTE`: average submitted CS calls per subqueue.

Times are reported in microseconds as average values; selected stages also report the maximum observed value over the 120-submit window.

## How to compare

Keep the game scene, resolution, graphics settings, and FPS cap identical between the stock driver and PanVK. Capture the PanVK summary together with the game's GPU frame time and executor time. These counters measure CPU-side driver work; they do not measure GPU execution time or prove that the GPU is saturated.

The instrumentation does not change semaphore ordering, CSF submission ordering, resource requests, or command-buffer contents.
