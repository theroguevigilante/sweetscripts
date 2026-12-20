# Legacy manual thermal setup

**WARNING: DO NOT MIX THESE FILES WITH THE AUTOMATED SETUP.**

These scripts and config were superseded by the automated stack:

- **LACT daemon** (`lactd` runit service, `/etc/lact/config.yaml`) owns the GPU.
- **auto-cpufreq daemon** (`auto-cpufreq` runit service, `/etc/auto-cpufreq.conf`) owns CPU governor, EPP, turbo, frequency limits, AC/battery switching, and `platform_profile`.
- **asus-fan-boost** runit oneshot sets `fan_boost_mode = 1` at boot.
- **thermald** and **cpupower** runit services are disabled. Do not re-enable them.

Do not run, install, or enable anything in this directory while the automated
stack is active. Running these will fight auto-cpufreq and cause frequency/profile
churn.

Kept for reference only (old manual stack):

- `powermode` - manual CPU/fan/profile mode switcher; superseded by auto-cpufreq + asus-fan-boost.
- `thermal-guard` - custom temperature-driven CPU frequency cap; superseded by auto-cpufreq.
- `thermal-conf.xml` - old thermald RAPL config; thermald disabled.

Read-only diagnostic helpers remain active in the parent directory:

- `thermal-log` - CSV thermal sampler (does not change system settings).
- `fan-rpm` - read-only EC fan RPM reader.
