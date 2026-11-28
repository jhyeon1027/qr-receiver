# QR receiver

Receives files sent as a stream of QR codes (`qrsend`) with the phone or webcam camera.
Open https://jhyeon1027.github.io/qr-receiver/ and point the camera at the sender's screen.
Everything runs in the browser; received data is not uploaded anywhere.

Third-party code inlined in `index.html`: [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.6 (MIT; zxing-cpp, Apache-2.0),
Brotli decoder from [google/brotli](https://github.com/google/brotli) 1.1.0 (MIT).
