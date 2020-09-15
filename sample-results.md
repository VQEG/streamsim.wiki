# Sample Results

Hereby some sample results are provided concerning a cut scene of the Sintel movie. It was encoded with ffmpeg as HEVC video with the following settings:

- General settings:
 - frame rate: 25fps
 - resolution: 1920px x 780px
 - bit rate: 1000 bps
- Codec specific settings:
 - [preset](https://trac.ffmpeg.org/wiki/Encode/H.264#crf): medium
 - keyint: 100
 - min-keyint: 5
 - bpyramid
 - maximum number of consecutive b-frames: 4

> `!!!` The video links below are currently hosted on GigaMove. Note that these links will change within the next two weeks, when the data is uploaded on a fixed server. Password for downloading the data is: `StreamSim`.

|Video Name|Packetization|Manipulation Settings|
|---|---|---|
|[SRC0_HRC0.avi](https://gigamove.rz.rwth-aachen.de/d/id/Hdj8aST3gWbfxp)|UDP/RTP/MPEGTS|offline manipulation (telchemy), 4 state markov model, PBA: 2%, PBC: 3%, G: 1%, B: 5% |
|[SRC0_HRC1.avi](https://gigamove.rz.rwth-aachen.de/d/id/SbqCErtAgvy9ye)|UDP/RTP/MPEGTS|offline manipulation (telchemy), P.NAMS/P.BNAMS 4 state markov model, loss ratio: 3%, gap ratio: 5% |
|[SRC0_HRC2.avi](https://gigamove.rz.rwth-aachen.de/d/id/zcrG5sSzWX2K9c)|UDP/MPEGTS|offline manipulation (telchemy), 4 state markov model, , PBA: 2%, PBC: 3%, G: 1%, B: 5% |
|[SRC0_HRC3.avi](https://gigamove.rz.rwth-aachen.de/d/id/vzUT2wbUonwYf7)|UDP/MPEGTS|offline manipulation (telchemy), P.NAMS/P.BNAMS 4 state markov model, loss ratio: 3%, gap ratio: 5% |
|[SRC0_HRC4.avi](https://gigamove.rz.rwth-aachen.de/d/id/3aaSDSXBCLvbCs)|UDP/RTPMPEGTS|online manipulation (tc/netem), delay: 5ms, jitter: 3ms, jitter distribution: uniform, loss mode: random, loss rate: 1% |
|[SRC0_HRC5.avi](https://gigamove.rz.rwth-aachen.de/d/id/yoBU9Ae9LSJFa5)|UDP/RTP/MPEGTS|online manipulation (tc/netem), delay: 0ms, jitter: 0ms, loss mode: random, loss rate: 1%  |
|[SRC0_HRC6.avi](https://gigamove.rz.rwth-aachen.de/d/id/A2WtectrkPbEyS)|UDP/MPEGTS|online manipulation (tc/netem), delay: 5ms, jitter: 3ms, jitter distribution: uniform, loss mode: random, loss rate: 1% |
|[SRC0_HRC7.avi](https://gigamove.rz.rwth-aachen.de/d/id/QrNGo69ovdJdPQ)|UDP/MPEGTS|online manipulation (tc/netem), delay: 0ms, jitter: 0ms, loss mode: random, loss rate: 1% |

For comparision the [reference video signal](https://gigamove.rz.rwth-aachen.de/d/id/e3vLmDUFnxaD4j) is provided too.