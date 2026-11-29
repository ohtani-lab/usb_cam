# Upstream information

Upstream repository:
https://github.com/ros-drivers/usb_cam

Upstream branch:
`main`

Upstream commit used as the BPS base:
`772b25f4e2e8f94f54501a32d36c3bffca56141d`

Fork repository:
https://github.com/ohtani-lab/usb_cam

BPS-specific changes can be inspected with:

```bash
git diff 772b25f4..HEAD
git log --oneline 772b25f4..HEAD
```

BPS changes:

- Configure white balance, exposure, and focus using V4L2 control IDs.
- Apply the manual exposure time when automatic exposure is disabled.
- Skip disabling autofocus on cameras that do not expose that control.
