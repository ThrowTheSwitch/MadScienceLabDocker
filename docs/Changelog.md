# 🌱 MadScienceLab Changelog

This format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses a convention inspired by [Semantic Versioning](https://semver.org/spec/v2.0.0.html) but tracks Ceedling’s version with a letter appendix for Docker image changes.

---

# [1.2.3] — 2026-12-07

## 🌟 Added

- Updated Ceedling to 1.2.3 gem

---

# [1.2.2] — 2026-10-31

## 🌟 Added

- Updated Ceedling to 1.2.2 gem

---

# [1.2.1] — 2026-10-24

## 🌟 Added

- Updated Ceedling to 1.2.1 gem

---

# [1.2.0] — 2026-10-21

## 🌟 Added

- Updated Ceedling to 1.2.0 gem

---

# [1.1.10] — 2026-10-07

## 🌟 Added

- Updated Ceedling to 1.1.10 gem

---

# [1.1.9] — 2026-09-20

## 🌟 Added

- Updated Ceedling to 1.1.9 gem

---

# [1.1.8] — 2026-09-10

## 🌟 Added

- Updated Ceedling to 1.1.8 gem

---

# [1.1.7] — 2026-09-03

## 🌟 Added

- Updated Ceedling to 1.1.7 gem

---

# [1.1.6] — 2026-08-25

## 🌟 Added

- Updated Ceedling to 1.1.6 gem

---

# [1.1.5] — 2026-08-19

## 🌟 Added

- Updated Ceedling to 1.1.5 gem

## ⚠️ Fixed

- Fixed Github workflows to push images to Docker Hub without leading `v` in semantic tag.

# [1.1.4] — 2026-08-13

## 🌟 Added

- Updated Ceedling to 1.1.4 gem

---

# [1.1.3] — 2026-08-07

## 🌟 Added

- Updated Ceedling to 1.1.3 gem

---

# [1.1.2] — 2026-07-27

## 🌟 Added

- Updated Ceedling to 1.1.2 gem

## ⚠️ Changed

- Refactored Github workflows to more smartly create, validate, and publish Docker images.

---

# [1.1.1] — 2026-07-23

## 🌟 Added

- Updated Ceedling to 1.1.1 gem

---

# [1.1.0] — 2026-07-23

## 🌟 Added

- Updated Ceedling to 1.1.0 gem
- Added Valgrind to the plugins variants manifest (previoulsy added but unadvertised)
- Added Cppcheck

## 💪 Fixed

- Fixed container path handling to make all tools available to any user (including `root` user if the container is run with root access).

## ⚠️ Changed

- Updated base image to latest stable `minideb:trixie`
- Changed Ceedling gem installation:
   1. Prefers gems bundled with Ruby rather than getting latest dependencies if version constraints are met.
   1. Disabled RDoc documentation generation that can break builds because of RDoc’s custom Ruby parser failures.