# Lab Mid: LAN-Based GPU Video Rendering

## Student Information

| Field | Details |
|---|---|
| **Student Name** | Ahmad Umair |
| **Registration Number** | FA22-BSE-093 |
| **Course** | CSC-334 Parallel and Distributed Computing |
| **Project** | Remote GPU Rendering of a CapCut Video over a Direct LAN Cable |

## Project Overview

This project demonstrates a client-worker architecture for video rendering over a direct
Ethernet LAN connection. A video exported on the client laptop is transferred to a
second computer (the GPU worker). The worker uses FFmpeg and an available hardware
video encoder to process the video, then transfers the output back to the client.
SHA-256 checksums are used to verify file integrity during transfer.

The system is designed to work over a direct cable without requiring a router or
internet connection for the LAN transfer.

> **Evidence note:** The screenshots and measured run values included in this supplied
> project archive are from the original demonstration environment. They are retained
> as reference examples and are not claimed as Ahmad Umair's own hardware test.
> Run the project on your two computers and replace the sample screenshots and
> measurements with your own results before submitting as practical evidence.

## Demo Video

[Watch the supplied demonstration video](https://drive.google.com/file/d/1bxh7_HC0YvGm0WkQsyjYMnPhuws50Hjr/view?usp=sharing)

## 1. System Architecture

| Component | Client laptop | GPU worker laptop |
|---|---|---|
| Main responsibility | Selects and uploads the video; downloads the result | Receives the video and performs hardware-accelerated encoding |
| Main program | `client/` and `lan/3_RENDER_CAPCUT_CLIP.bat` | `server/` and `START_GPU_WORKER.bat` |
| Communication | Ethernet / TCP | Ethernet / TCP |
| Default worker port | 5050 | 5050 |
| Integrity checking | Verifies returned output | Verifies uploaded input |

### Processing flow

```text
CapCut video export
       |
       v
Client application
       |
       | 1. Connect and authenticate
       | 2. Upload video + SHA-256 verification
       v
GPU worker
       |
       | 3. FFmpeg hardware-accelerated encoding
       | 4. Prepare output + SHA-256
       v
Client application
       |
       | 5. Download and verify output
       v
Rendered video file
```

## 2. Project Requirements

- Two computers connected through Ethernet.
- Python installed on the computers.
- FFmpeg installed and available in PATH.
- A supported hardware video encoder on the worker for GPU-accelerated encoding.
- Windows firewall permission for the worker's TCP port (default 5050).
- A video file exported from CapCut or another supported source.

If hardware encoding is unavailable, check the worker's detected capabilities and
configuration. Do not report GPU acceleration unless the worker confirms that a
hardware encoder was actually used.

## 3. How to Run the Project

### A. Prepare the GPU worker laptop

1. Extract `GPU_Worker_Laptop.zip` on the worker laptop.
2. Install the dependencies listed in `requirements-server.txt`.
3. Install FFmpeg and make sure `ffmpeg` is available from Command Prompt.
4. Run `START_GPU_WORKER.bat` as Administrator.
5. Read the terminal output and confirm the worker is listening on the configured port.
6. Note the worker computer's actual Ethernet IP address.

### B. Prepare the client laptop

1. Extract the main project folder.
2. Install the dependencies from `requirements-client.txt`.
3. Open `lan/config.bat` and set the worker IP, port, and shared token to match the worker.
4. Connect both computers using Ethernet.
5. Run `lan/2_CHECK_CONNECTION.bat` and confirm the connection succeeds.
6. Export a test video from CapCut.
7. Run `lan/3_RENDER_CAPCUT_CLIP.bat` and follow the on-screen instructions.

### C. Verify the output

1. Confirm that the client reports a successful upload.
2. Check the worker log for the selected encoder and completed render.
3. Confirm that the rendered output is downloaded to the configured output folder.
4. Confirm that the SHA-256 verification succeeds.
5. Play the output video and check its picture, duration, and audio.

For detailed network configuration and troubleshooting, read
[LAN_TESTING_GUIDE.md](LAN_TESTING_GUIDE.md).

## 4. Sample Demonstration Results

The following values are preserved from the archive's original demonstration.
They are included to explain the type of output the program can produce; they are
not verified measurements from the student’s own computer.

| Metric | Original demonstration value |
|---|---:|
| Input video | 1280 × 720, H.264 |
| Input duration | 78.65 seconds |
| Hardware encoder | Intel Quick Sync (`h264_qsv`) |
| Upload time | 8.31 seconds |
| GPU render time | 13.89 seconds |
| Reported encoding speed | 192 fps (6.42× real time) |
| Output size | 14.3 MB |
| Integrity | SHA-256 verification reported successful |

Actual results depend on the computers, GPU, encoder support, video, network speed,
and selected encoding settings. Replace this table with measurements from your own
successful test before submitting practical results.

## 5. Screenshots

The `client-side/` and `server-side/` folders contain screenshots from the supplied
reference demonstration. They are retained to illustrate the client and worker
interfaces. They contain original demonstration machine details, so they should not
be represented as screenshots of Ahmad Umair's own run. Capture fresh screenshots
after running the project on your machines.

## 6. Project Folder Structure

| Folder / file | Purpose |
|---|---|
| `client/` | Client command-line interface, connection handling, GUI, and local rendering |
| `server/` | Worker service, job management, hardware detection, and encoding engine |
| `common/` | Shared network protocol and FFmpeg helpers |
| `lan/` | Windows batch and PowerShell scripts for LAN setup and rendering |
| `client-side/` | Client-side reference screenshot and notes |
| `server-side/` | Worker-side reference screenshot and notes |
| `GPU_Worker_Laptop.zip` | Separate package for setting up the GPU worker |
| `requirements-client.txt` | Client Python dependencies |
| `requirements-server.txt` | Worker Python dependencies |
| `LAN_TESTING_GUIDE.md` | Detailed test and troubleshooting guide |

## 7. Conclusion

The project demonstrates distributed video processing using a client-worker model.
The client sends a video to a remote worker over a direct LAN connection. The worker
processes the video with FFmpeg and a supported hardware encoder, then returns the
result. Authentication, progress reporting, and SHA-256 verification help make
the transfer and rendering workflow reliable.

**Prepared by:** Ahmad Umair  
**Registration No.:** FA22-BSE-093
