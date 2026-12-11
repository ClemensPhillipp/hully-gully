# Hully Gully

Coordinates a tilt servo with two independently driven DC motor channels for the ride’s moving platforms.

[Hully Gully on mini-fair](https://mini-fair.com/en/model/hully-gully/)

[Building instructions](https://mini-fair.com/wp-content/uploads/2025/10/Anleitung.pdf) · [Wiring diagram](https://mini-fair.com/wp-content/uploads/2025/10/wiring_hully_gully.pdf) · [STL files on Cults3D](https://cults3d.com/en/3d-model/game/3d-printable-hully-gully-ride-ho-scale)

## Build and upload

1. Copy [`hully-gully.ino`](hully-gully.ino) into a folder named `hully-gully` and open it in the Arduino IDE.
2. In Boards Manager, install the package for the board specified in the wiring diagram. Select your board and serial port under **Tools**.
3. Install **Servo** from Library Manager. Click **Verify** and then **Upload**. Leave the motor supply disconnected during upload.

## Pin assignments

These are the pin numbers used by the sketch. Use the model documentation for the power supply and complete wiring.

| Arduino pin | Connection |
| --- | --- |
| D10, D5, D6 | Motor channel A enable, IN1 and IN2 |
| D11, D7, D8 | Motor channel B enable, IN3 and IN4 |
| D9 | Tilt servo |

## Configuration

Set `minPos` and `maxPos` for tilt travel and `maxspeed`, `spinning_time` and `pause_time` for the motor cycle.

## License

The original mini-fair firmware and repository documentation are covered by the [MIT License](LICENSE). See [third-party notices](THIRD_PARTY_LICENSES.md) for the Arduino platform and libraries. Downloadable model files follow the terms on their own listing.
