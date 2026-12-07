# Client Side — Ahmad Umair (FA22-BSE-093)

The client laptop selects the exported video, connects to the GPU worker, uploads the
video, receives progress updates, and downloads the rendered output.

**Student:** Ahmad Umair  
**Registration Number:** FA22-BSE-093

![Client-side reference demonstration](client_render_output.png)

> This image is retained from the supplied sample project. It is not evidence of a
> run performed on Ahmad Umair's own computer. Replace it with a fresh screenshot
> after completing your own test.

## Client workflow

1. Export a video from CapCut in MP4 format.
2. Configure the worker IP, port, and token in `lan/config.bat`.
3. Run `lan/2_CHECK_CONNECTION.bat` to test connectivity.
4. Run `lan/3_RENDER_CAPCUT_CLIP.bat` to upload and start rendering.
5. Wait for the output to download and for checksum verification to complete.
6. Play the resulting video to verify picture and sound.

## Relevant client files

- `client/cli.py` — command-line interface.
- `client/connection.py` — client connection and transfer handling.
- `client/gui.py` — graphical interface.
- `client/local_render.py` — local rendering support.
- `lan/3_RENDER_CAPCUT_CLIP.bat` — client-side launch script.

Back to the [main project report](../README.md).
