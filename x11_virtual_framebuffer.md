# X11 Virtual Framebuffer

## Question

I'm not familiar with the X11 virtual framebuffer. What is this? What is it doing?

## Answer

`Xvfb` is a headless X11 display server. In plain terms, it gives GUI programs a fake screen to draw onto even when the container has no physical monitor or GPU attached.

In this project, it exists so IB Gateway can still start as a graphical Linux application even though the container is meant to run unattended. The startup script sets `DISPLAY=:1`, launches `Xvfb`, waits for the X11 socket to appear, and only then starts the rest of the stack. If VNC is enabled, `x11vnc` attaches to that same virtual display so you can inspect the UI remotely.

## Evidence

- The README defines `Xvfb` as “a X11 virtual framebuffer to run IB Gateway Application without graphics hardware”: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L17)
- The image installs `xvfb` and prepares `/tmp/.X11-unix`, which is where X11 sockets live: [Dockerfile.template](/Users/arthurvargas/dev/ib-gateway-docker/Dockerfile.template#L92), [Dockerfile.template](/Users/arthurvargas/dev/ib-gateway-docker/Dockerfile.template#L103)
- The startup code exports `DISPLAY=:1` and launches `Xvfb $DISPLAY -ac -screen 0 1024x768x16`: [image-files/scripts/run.sh](/Users/arthurvargas/dev/ib-gateway-docker/image-files/scripts/run.sh#L48)
- The helper waits for `/tmp/.X11-unix/X${DISPLAY_NUM}` before continuing, confirming that the virtual X server must be ready before later steps run: [image-files/scripts/common.sh](/Users/arthurvargas/dev/ib-gateway-docker/image-files/scripts/common.sh#L267)
- If VNC is configured, `x11vnc` connects to the same display to expose the UI: [image-files/scripts/run.sh](/Users/arthurvargas/dev/ib-gateway-docker/image-files/scripts/run.sh#L57)
