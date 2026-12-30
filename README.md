# Kerui Chen

I build software for small devices and interactive tools for musicians. My interests include computer vision and robotics, especially how robots use visual information to pick up and handle objects.

Two problems I keep coming back to: how to save a practice session when the network drops, and how to correct a mistimed note without moving the rest of a phrase.

[keruic486@gmail.com](mailto:keruic486@gmail.com)

## Selected projects

### [Raspberry Pi Growth Dashboard](https://github.com/kxc1006/raspberry-pi-growth-dashboard)

A practice journal for a 480 × 320 touchscreen. Two browser tabs can log practice offline without overwriting each other. If the connection drops after SQLite commits a session, a retry returns the original receipt instead of counting it twice.

[How writes work](https://github.com/kxc1006/raspberry-pi-growth-dashboard#architecture) · [Offline tests](https://github.com/kxc1006/raspberry-pi-growth-dashboard/blob/main/test_ui.cjs) · [10,000-entry benchmark on a Pi 5](https://github.com/kxc1006/raspberry-pi-growth-dashboard#keeping-a-long-journal-responsive)

### [Melody Ink](https://github.com/kxc1006/melody-ink)

I play bass and guitar. Melody Ink lets me find a melody by ear, tap its rhythm and edit it in the browser. Its timing engine can snap a selection to the beat while preserving the notes that follow.

[Open the editor](https://kxc1006.github.io/melody-ink/) · [Timing design and benchmark](https://github.com/kxc1006/melody-ink#why-a-local-grid) · [Timing engine](https://github.com/kxc1006/melody-ink/blob/main/quantize.js) · [Test cases](https://github.com/kxc1006/melody-ink/blob/main/tests/quantize-test.cjs)

### [Echo Warehouse](https://github.com/kxc1006/echo-warehouse)

Two players have six minutes to find a beacon and escape. The host coordinates shared loot and extraction. A two-process test checks that each player gets the right cargo after they leave together.

[Watch the preview](https://github.com/kxc1006/echo-warehouse#echo-warehouse) · [Game state](https://github.com/kxc1006/echo-warehouse/blob/main/game.gd) · [Reproduce the co-op test](https://github.com/kxc1006/echo-warehouse/blob/main/docs/QA.en.md)

## Computer vision and IoT

- [CS555: Video understanding](https://github.com/kxc1006/CS555) · Research notes on what single frames miss when the order of actions matters.
- [CS437: PiCar and AWS IoT](https://github.com/kxc1006/cs437) · Coursework on a camera-equipped Raspberry Pi car, object detection and fleet telemetry over MQTT.
- [Portfolio Dashboard](https://github.com/kxc1006/raspberry-pi-portfolio-dashboard) · A read-only touchscreen display for prices and market sessions, with a demo that needs no account.

## Education

- **University of Illinois Urbana-Champaign** · Master of Computer Science, 2025
- **University of Miami** · B.S. in Computer Science, 2024

Outside of software, [Bass & Books](https://github.com/kxc1006/bass-and-books) is my reading journal and bass repertoire.
