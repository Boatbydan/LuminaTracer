# Lumina Tracer · 觅光者

Language: [English](README_EN.md) | [中文](README_CN.md)

> A vision care toolkit

**Lumina Tracer** brings visual field testing, visual acuity testing, and an editable color-variable Amsler grid into one desktop application. It helps users record and observe their vision with an ordinary computer display. It is intended for research, education, and non-clinical preliminary screening, and cannot replace a professional examination or diagnosis.

## Current availability

**To protect user privacy, we currently distribute downloadable desktop packages only; an online version is not available yet.** Users download and extract the package to run it on their own computers. Online testing and cloud account sync are not currently offered. Account profiles and test records are stored on the user's computer by default.
Registration in the app creates a local profile and does not require email verification.

Check [Releases](https://github.com/Boatbydan/LuminaTracer/releases) for the platforms and versions actually available.

## Core features

| Feature | First version | Current capability |
| --- | --- | --- |
| Visual field testing | v1.0.0 | Standard and rapid modes; reference tests based on past records; sensitivity and grayscale maps. |
| Color-variable Amsler grid | v1.2.0 | Adjust grid and colors, mark perceived distortion or blur, and save a record. |
| Visual acuity testing | v1.3.0 | Calibrate screen size and viewing distance, complete a both-eye or single-eye tumbling E test, and view results in LogMAR, five-point, and Snellen formats. |
| Profiles and reports | Evolving | Manage local profiles and history; view, filter, and delete reports in one hub; use the Chinese or English interface. |

## Download and get started

1. Choose an available platform package from [Releases](https://github.com/Boatbydan/LuminaTracer/releases) and verify the supplied SHA-256 checksum.
2. Extract it. Run `LuminaTracer.exe` on Windows, or follow that release's instructions to launch `LuminaTracer` on macOS or Linux.
3. Create a local profile and sign in on first launch, then choose a test from the dashboard.

## Usage guide

Video tutorial: [LuminaTracer home visual field testing](https://www.bilibili.com/video/BV1bLoDBeEWr)

When Lumina Tracer starts, it opens the sign-in or registration page. On first use, choose an email-formatted account name and password. Email verification is not currently required.

### Visual field testing (since v1.0.0)

Open the visual field module from the dashboard and follow the on-screen guidance for viewing distance, brightness, eye, and mode. Cover the eye that is not being tested and keep looking at the central cross. Press the spacebar when you notice a stimulus in your peripheral vision. Review the report afterward. If you have a previous visual field record, you can also choose a reference test.

### Color-variable Amsler grid (since v1.2.0)

- Choose settings: Open the grid module and select the colors and grid size.
- Mark what you see: Use the grid to mark perceived distortion, blur, or other changes.

### Visual acuity testing (since v1.3.0)

Use the on-screen card-width guide to calibrate the display and set your actual viewing distance. Choose the both-eye workflow or a single-eye test, then press the arrow key matching the opening of each tumbling E. The both-eye workflow prompts you to switch eyes and rest. View the results in the report hub. Results from different devices or calibration conditions may not be directly comparable.

### Reviewing records

Open history in each test module, or use the report hub to view, filter, and delete saved reports. Confirm that a record is no longer needed before deleting it.

## Why the project exists

> I am someone who has been plagued by eye problems. During my long journey seeking medical help, I discovered that the limited equipment in hospitals cannot actually meet patients' needs. For example, booking a visual field test often requires waiting for days. So, can we use home devices to achieve more flexible visual field testing?
>
> Even though the hardware foundation of electronic screens cannot compare to professional Humphrey visual field analyzers, everyone can have more time and freedom to conduct tests.
>
> I hope to explore the potential of electronic devices in ophthalmic testing. Darkness may have already appeared before our eyes, which makes us yearn for light even more. This is why I named it “觅光者” (Light Seeker).

## Interfaces and tutorials

### Video tutorial

- [LuminaTracer home visual field testing](https://www.bilibili.com/video/BV1bLoDBeEWr)

The video covers an earlier version. The v1.3.0 screenshots below show the updated interface; older screenshots are retained under their version headings. Follow the instructions in the current app.

### v1.3.0 — Refreshed interface and visual acuity testing

#### Sign-in and dashboard

| Sign-in · light and shadow grid design | Dashboard · test entry points |
| --- | --- |
| ![v1.3.0 sign-in interface with black and white grids](image/v1.3.0/sign_up.jpg) | ![v1.3.0 dashboard with landscape background, test modules and recent activity](image/v1.3.0/main_page.jpg) |

#### Visual acuity testing

| Preparation · calibration status and eye selection | Tumbling E · direction response and feedback |
| --- | --- |
| ![v1.3.0 visual acuity preparation with calibration status and both-eye or single-eye workflows](image/v1.3.0/acuity_prep.jpg) | ![v1.3.0 tumbling E interface with directional controls and response feedback](image/v1.3.0/acuity_testing.jpg) |

#### Visual field testing and report

| Preparation · eye and test strategy selection | Test in progress · fixation target | Report · parameters, reliability and maps |
| --- | --- | --- |
| ![v1.3.0 visual field preparation with calibration entry, eye and strategy selection](image/v1.3.0/vsion_check_comein.jpg) | ![v1.3.0 visual field test with central fixation target and test controls](image/v1.3.0/vision_check_testing.jpg) | ![v1.3.0 visual field report with test parameters, reliability indicators, sensitivity values and grayscale map](image/v1.3.0/vsion_check_report.jpg) |

#### Color-variable Amsler grid

| Configuration · eye, colors and grid size | Test interface · colored grid and marking tools | Grid marking · distortion, missing areas and blur |
| --- | --- | --- |
| ![v1.3.0 Amsler grid settings with eye selection, color schemes and grid size](image/v1.3.0/grid_setting.jpg) | ![v1.3.0 colored Amsler grid with fixation point and marking toolbar](image/v1.3.0/gird_testing.jpg) | ![v1.3.0 Amsler grid editor with distortion, missing-area and blur markings](image/v1.3.0/grid_draw.jpg) |

### v1.2.0 — Color-variable Amsler grid and test record management

| Grid editing | Grid settings | Report management |
| --- | --- | --- |
| ![Grid editing](image/v1.2.0/grid_report.jpg) | ![Grid settings](image/v1.2.0/grid_setup.jpg) | ![Report management](image/v1.2.0/report_manange.jpg) |

### v1.1.0 — Expanded dashboard and bilingual interface

| User interface | Settings |
| --- | --- |
| ![User interface](image/v1.1.0/user_screen.png) | ![Settings](image/v1.1.0/setting.png) |

### v1.0.0 — Registration, sign-in, and visual field testing

| Registration and sign-in | Test preparation | Test and report |
| --- | --- | --- |
| ![Registration](image/v1.0.0/signup.jpg) | ![Preparation](image/v1.0.0/prepare.jpg) | ![Test in progress](image/v1.0.0/testing.jpg) |
| ![Sign-in](image/v1.0.0/signin.jpg) | ![Start test](image/v1.0.0/start_test.jpg) | ![Report](image/v1.0.0/report.jpg) |

## Changelog

### v1.3.0 · Current iteration

- Major visual and interaction update across the dashboard, test, and report pages.
- Added visual acuity testing with display and viewing-distance calibration, tumbling E optotypes, both-eye or single-eye workflows, and multiple result formats.

### v1.2.0

- Expanded test record management with categorized browsing and record marking.
- Added a color-variable Amsler grid with configurable size and colors for marking perceived distortion, blur, and other changes.

### v1.1.0

- Expanded the user dashboard and customization options, including theme colors.
- Improved the code structure.
- Refined the visual field test process to better resist interference.
- Added Chinese and English interfaces.

### v1.0.0

- Initial release.
- Added basic visual field testing with a workflow similar to an HFA test.
- Added reference testing based on earlier results to observe changes over time.
- Added sensitivity maps and grayscale maps to help users understand results.
- Added user profiles and historical test records.

## Limitations

Display brightness, size, color, ambient light, and viewing distance affect results. This app is for research, education, and non-clinical preliminary screening only. Do not use it for self-diagnosis or treatment decisions. If you notice changes in vision, visual field loss, or other eye discomfort, seek a qualified eye examination.

## TODO

- [ ] Develop a more rigorous calibration method.
- [ ] Improve the algorithm's normal visual field reference.
- [ ] Expand report tracking and analysis.
- [ ] Explore camera-based gaze tracking.
- [ ] Continue improving the interface.
- [ ] Add a 30-2 test mode.
- [ ] Other features.

## Disclaimer

This project is for research, educational demonstration, and non-clinical preliminary screening only.

Lumina Tracer is not a professional medical diagnostic technology. Display brightness, ambient light, and calibration can affect results. If you notice changes in vision, visual field loss, or eye discomfort, seek an examination at a qualified medical facility.

## License

See [LICENCE](LICENCE) for the current MIT License text covering materials distributed under it.
