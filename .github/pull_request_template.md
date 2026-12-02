## Summary

Provide a concise description of the changes introduced in this pull request and the problem they solve.

## Related Issues / Tickets

Closes #(issue number) or Related to #(issue number)

## Type of Change

Please mark the options that apply:

- [ ] **Bug fix** (non-breaking change fixing an issue)
- [ ] **New feature** (non-breaking change adding functionality)
- [ ] **Breaking change** (fix or feature causing existing API, topics, or calibration format to change)
- [ ] **Calibration / Capture** (updates to `stereo_calibration/` or sample apps)
- [ ] **Documentation** (updates or additions to documentation)

## Affected Components

- [ ] ROS 2 Driver (`zedx_one_ros2/`)
- [ ] Capture Library / Samples (`lib/`, `sample*`)
- [ ] Stereo Calibration (`stereo_calibration/`)

## Testing & Verification

Describe the testing performed to verify these changes:

- [ ] **Build**: `colcon build` / CMake build succeeds cleanly on target platform
- [ ] **Hardware / Real Camera**: (specify Jetson model, ZED X One mono/stereo setup, JetPack version)
- [ ] **Calibration / Image Quality Verification**: (describe verification)

## Checklist

- [ ] My code adheres to the project's coding and style standards.
- [ ] I have updated corresponding documentation (e.g., `README.md` or `docs/`) where necessary.
- [ ] If this change requires updating pinned versions in `oprones_full_autonomy`, I have opened or planned a corresponding manifest update (`repos/*.repos` and `repos/*_exact.repos`).
- [ ] I have checked that no credentials, tokens, or sensitive information are introduced.
