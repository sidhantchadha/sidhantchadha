# Sidhant Chadha

Senior iOS engineer at T-Mobile. 10+ years building mobile platforms:
reusable SDKs, payment hardware integration, and on-device machine
learning. Author of a book on CoreML and Vision.

## What I work on

- **iOS platform engineering** in Swift and C++: SDK design, app
  architecture, and the performance work that keeps large apps honest.
- **Hardware integration** over ExternalAccessory: payment terminals,
  label printers, and the unglamorous protocols that have to work every
  single time, in stores, on real networks.
- **On-device ML** with CoreML and Vision: model latency, compute-unit
  selection across Neural Engine, GPU, and CPU, and shipping inference
  that respects the battery.

## Shipped

- [Klyria](https://apps.apple.com/us/app/klyria/id6753103565), my own
  clipboard app on the App Store.
- [T-Life](https://apps.apple.com/us/app/t-life/id1111876388) at
  T-Mobile, where I work on the iOS platform behind the retail and
  account experience.

## Open source

Tools I built because the existing ones did not tell me the truth:

- [CoreMLBench](https://github.com/sidhantchadha/CoreMLBench): a Core ML
  benchmarking toolkit. Latency, throughput, and memory across Neural
  Engine, GPU, and CPU, with seeded synthetic inputs, warmup separation,
  percentiles, and reports you can commit next to the model.
- [HangWatch](https://github.com/sidhantchadha/HangWatch): a main-thread
  stall detector for iOS. Watchdog ping, early warning while the freeze
  is still happening, breadcrumbs instead of fake stacks, signposts for
  Instruments, frame pacing stats, and a SwiftUI debug HUD.
- [ProvisionKit](https://github.com/sidhantchadha/ProvisionKit): inspect,
  diff, and expiry-check provisioning profiles from the command line and
  from Swift, with CI-friendly exit codes. For the moment signing breaks
  and the error message says nothing useful.
- [QuickLookIPA](https://github.com/sidhantchadha/QuickLookIPA): a macOS
  SwiftUI app for inspecting, analyzing, and resigning iOS IPA files.
- [IPASigner](https://github.com/sidhantchadha/IPASigner): a native macOS
  app for re-signing IPA files with new provisioning profiles and
  certificates.
- [SmartSight](https://github.com/sidhantchadha/SmartSight): real-time
  object recognition to speech for visually impaired users, built with
  CoreML in 2018 and still the project I am proudest of.

## Currently

Building VectorStudio, a compiler co-pilot for iOS (private for now):
edit on the phone, compile on real ARM64 hardware at home, and treat
the generated assembly as a first-class view instead of a build log.

United States. iOS, Swift, C++.
