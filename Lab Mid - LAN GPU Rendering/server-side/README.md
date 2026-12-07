# GPU Worker Side — Ahmad Umair (FA22-BSE-093)

The worker laptop runs the server component. It accepts an authenticated client
connection, receives the input video, invokes FFmpeg with an available encoder,
and sends the rendered output back to the client.

**Student:** Ahmad Umair  
**Registration Number:** FA22-BSE-093

![GPU-worker reference demonstration](worker_reference_result.png)

> This image and its displayed measurements are from the original supplied
> demonstration. They are reference material only, not results from Ahmad Umair's
> own computer. Replace this image with a fresh worker screenshot after your test.

## Worker workflow

1. Extract `GPU_Worker_Laptop.zip`.
2. Install the server dependencies and FFmpeg.
3. Configure the worker IP, port, and shared token.
4. Run `START_GPU_WORKER.bat` as Administrator.
5. Confirm that the worker starts listening and note the detected GPU/encoder.
6. Keep the worker running while the client submits a video.
7. Check the worker log for upload verification, encoding completion, and output delivery.

## Relevant worker files

- `server/worker.py` — worker server and client session handling.
- `server/engine.py` — encoding engine.
- `server/jobs.py` — job lifecycle and queue management.
- `server/hardware.py` — hardware and encoder detection.
- `common/` — shared protocol and FFmpeg utilities.

Back to the [main project report](../README.md).
