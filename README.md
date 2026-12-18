# hikingsim-live-runner

Runs the twice-daily bake of live season data (weather, snowpack, fires) for a hiking simulator and publishes the
result to [rodclemen/hikingsim-live](https://github.com/rodclemen/hikingsim-live), the public data repo the app reads.

This repo holds only the workflow. The app's code stays private; the workflow fetches it for the run with a read-only
token, and it's gone when the job ends.
