# UXTest workflow guide

Specify the user’s starting point, goal and observable success condition. Identify any required site state, viewport and participant characteristics. Keep the same task and initial conditions when comparing revisions.

Start with a bundled browser task to see the available journey evidence.

```bash
uxtest examples list
uxtest fixture run homepage-discovery
```

Inspect the saved screenshots and action trace for the step where the participant succeeded or stalled. Tie usability findings to specific observations and reproduce them before proposing changes. Mark findings from simulated users as such.

[Package setup and reference](README.md)
