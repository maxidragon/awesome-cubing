# Awesome Cubing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated software, libraries, data and hardware for speedcubing and the World Cube Association.

Everything a cuber or a cubing developer might want to build on: the official WCA stack, competition tooling, timers, trainers, solvers, scramblers, renderers, smart-cube protocols, robots, and the data behind it all.

*Metadata (`language` · ⭐stars) was checked in August 2026 and will drift. `⚠️ archived` and `💤 dormant` mark projects that are no longer maintained but are still worth knowing about.*

## Contents

- [Official WCA Software](#official-wca-software)
- [Regulations and Documents](#regulations-and-documents)
- [Running Competitions](#running-competitions)
- [National Federations](#national-federations)
- [Scramble Generation](#scramble-generation)
- [Timers](#timers)
- [Trainers and Practice Tools](#trainers-and-practice-tools)
- [Solve Analytics](#solve-analytics)
- [Solvers](#solvers)
- [Fewest Moves (FMC)](#fewest-moves-fmc)
- [Visualization and Rendering](#visualization-and-rendering)
- [Simulators and Computer Vision](#simulators-and-computer-vision)
- [Smart Cubes and Bluetooth](#smart-cubes-and-bluetooth)
- [Timing Hardware and Stackmat](#timing-hardware-and-stackmat)
- [Robots](#robots)
- [Data, APIs and Statistics](#data-apis-and-statistics)
- [Community Platforms and Databases](#community-platforms-and-databases)
- [Bots](#bots)
- [Libraries by Language](#libraries-by-language)
- [Notation and Parsing](#notation-and-parsing)
- [Command Line and Fun](#command-line-and-fun)
- [Learning Resources](#learning-resources)

## Official WCA Software

- [worldcubeassociation.org](https://github.com/thewca/worldcubeassociation.org) - The Rails monolith behind the WCA website: competitions, registration, results, admin, delegate tools and the v0 API. `Ruby` · ⭐402.
- [WCA Live](https://github.com/thewca/wca-live) - Official platform for entering and broadcasting live competition results. `Elixir` · ⭐80.
- [TNoodle](https://github.com/thewca/tnoodle) - The official scramble program used to generate scrambles for every WCA competition. `Kotlin` · ⭐467.
- [tnoodle-lib](https://github.com/thewca/tnoodle-lib) - The reusable scrambling engine behind TNoodle, embeddable in your own tools. `Java` · ⭐53.
- [WCIF](https://github.com/thewca/wcif) - Specification of the WCA Competition Interchange Format, the JSON schema every third-party competition tool speaks. · ⭐12.
- [wca-helpers](https://github.com/thewca/wca-helpers) - Shared helper functions and type definitions for working with WCA data and WCIF. `TypeScript` · ⭐5.
- [scrambles-matcher](https://github.com/thewca/scrambles-matcher) - Matches TNoodle scramble sets to rounds and results in a WCIF. `JavaScript` · ⭐4.
- [db-sanity-check](https://github.com/thewca/db-sanity-check) - Consistency checks run against the WCA results database. `Java` · ⭐1.
- [wca-components](https://github.com/thewca/wca-components) - React component library shared across WCA frontends. `SCSS`.
- [web-dev-docs](https://github.com/thewca/web-dev-docs) - Source of docs.worldcubeassociation.org, including the v0 API and OAuth guides. `Ruby`.
- [mark3](https://github.com/cubing/mark3) - Prototype of the deterministic, seed-based scramble software intended to replace TNoodle. `TypeScript` · ⭐1.
- [WCA v0 API](https://docs.worldcubeassociation.org/knowledge_base/v0_api.html) - Documentation for the public (unsupported) REST API and its three OAuth flows.
- [WCA Results Export](https://www.worldcubeassociation.org/export/results) - The full public results database as TSV or SQL, refreshed regularly, with a metadata endpoint for change detection.
- [wca-registration](https://github.com/thewca/wca-registration) - Standalone registration and payment service, merged back into the monolith in 2024. `Ruby` · ⭐5 · ⚠️ archived.
- [wca-workbook-assistant](https://github.com/thewca/wca-workbook-assistant) - Desktop app for processing competition result workbooks, superseded by WCA Live. `Java` · ⭐7 · ⚠️ archived.

## Regulations and Documents

- [wca-regulations](https://github.com/thewca/wca-regulations) - Source of the official WCA Regulations and Guidelines. · ⭐127.
- [wca-regulations-compiler](https://github.com/thewca/wca-regulations-compiler) - Builds, validates and renders the Regulations and their translations. `Python` · ⭐6.
- [wca-regulations-translations](https://github.com/thewca/wca-regulations-translations) - Community translations of the Regulations into dozens of languages. `Shell` · ⭐23.
- [wca-documents](https://github.com/thewca/wca-documents) - Official WCA documents, converted from Markdown to PDF and deployed automatically. `Shell` · ⭐20.

## Running Competitions

- [Groupifier](https://github.com/jonatanklosko/groupifier) - Generates groups, staff assignments and scorecards from a competition's WCIF; the standard organizer tool. `JavaScript` · ⭐11.
- [Competitor Groups](https://github.com/coder13/Competitor-groups) - Mobile-friendly viewer that shows competitors their groups and assignments (competitiongroups.com). `TypeScript` · ⭐11.
- [Delegate Dashboard](https://github.com/coder13/delegateDashboard) - Delegate-facing tool for editing groups, assigning roles and picking scramblers. `TypeScript` · ⭐12.
- [scoresheet](https://github.com/zhouyichen/scoresheet) - Standalone scorecard and scoresheet generator for WCA competitions. `JavaScript` · ⭐4.
- [scramble-table](https://github.com/cubing/scramble-table) - UI for the physical scrambling table at a competition. `TypeScript` · ⭐1.
- [scramble-display](https://github.com/cubing/scramble-display) - Custom HTML element that renders a scramble with a puzzle diagram, no JS knowledge required. `TypeScript` · ⭐26.
- [cubing/icons](https://github.com/cubing/icons) - Icon font and SVG set for WCA events, unofficial events and competition concepts. `TypeScript` · ⭐58.

## National Federations

- [CubingUSA](https://github.com/cubingusa/org) - Source of cubingusa.org, including regional championship tooling. `Python` · ⭐8.
- [Speedcubing Canada](https://github.com/Speedcubing-Canada/speedcubing-canada-web) - React and Flask site for the Canadian federation. `JavaScript` · ⭐8.
- [Speedcubing France](https://github.com/speedcubingfrance/speedcubingfrance.org) - Rails site with member management and a competition calendar. `Ruby` · ⭐6.

## Scramble Generation

- [twips](https://github.com/cubing/twips) - Twizzle Pattern Searcher, a general search engine for algs and scrambles on arbitrary twisty puzzles (formerly `twsearch`). `Rust` · ⭐50.
- [ksolve+ fork](https://github.com/cubing/ksolve-plus-fork) - Versioned mirror of ksolve+, the definition-file-driven solver used for scrambling exotic puzzles. `C++` · ⭐27.
- [pyTwistyScrambler](https://github.com/euphwes/pyTwistyScrambler) - Python scramble generation for a long list of twisty puzzles. `Python` · ⭐30.
- [scrambo](https://github.com/nickcolley/scrambo) - Small npm package generating scrambles for the common WCA events. `JavaScript` · ⭐28.
- [srScrambler](https://github.com/tdecker91/srScrambler) - Scramble generator that pairs with the puzzle-gen image renderers. `TypeScript` · ⭐12.
- [cube-scramble-cli](https://github.com/purarue/cube-scramble-cli) - Interactive terminal scrambler with history and a built-in stopwatch. `Python` · ⭐2.

## Timers

### Web

- [csTimer](https://github.com/cs0x7f/cstimer) - The de facto standard browser timer: every WCA event, deep statistics, smart-cube and Stackmat input. `JavaScript` · ⭐742.
- [CubeDesk](https://github.com/kash/cubedesk) - Open-source timer with accounts, matches and social features (cubedesk.io). `TypeScript` · ⭐178.
- [Nexus Timer](https://github.com/bryanlundberg/NexusTimer) - Modern Next.js timer with per-cube statistics and public profiles (nexustimer.com). `TypeScript` · ⭐82.
- [qqTimer](https://github.com/cubing/qqTimer) - Michael Gottlieb's minimal keyboard-driven timer, still the fastest thing to open in a browser tab. `JavaScript` · ⭐18.
- [ChaoTimer](https://github.com/nijixuchao/ChaoTimer) - Web and mobile timer popular in the Chinese cubing community. · ⭐14.
- [ZKT Timer](https://github.com/ibrhyyme/Zkt-Timer) - Timer with an algorithm trainer, smart-cube input, live rooms and WCA competition schedules (zktimer.app). `TypeScript` · ⭐4.
- [Cubeast](https://www.cubeast.com) - Commercial smart-cube timer with move-by-move analytics and training insights. · closed source.

### Desktop and Terminal

- [Prisma Puzzle Timer](https://github.com/alistairbill/prisma) - Maintained build of the classic Java desktop timer with Stackmat support. `Java` · ⭐10.
- [qubetimer](https://github.com/chin123/qubetimer) - Qt5 desktop timer with history and scramble previews. `C++` · ⭐5.
- [cursed-timer](https://github.com/dhruvasagar/cursed-timer) - Rubik's Cube timer that lives entirely in your terminal. `Rust` · ⭐7.

### Mobile

- [Twisty Timer](https://github.com/aricneto/TwistyTimer) - The most widely used open-source Android timer, with TNoodle scrambles and full statistics. `Java` · ⭐280.
- [CubeTime](https://github.com/CubeLabsNZ/CubeTime) - Polished SwiftUI iOS timer with iCloud sync and iPad keyboard support. `Swift` · ⭐140.
- [plusTimer](https://github.com/pluscubed/plusTimer) - Android timer built around TNoodle scrambles. `Java` · ⭐32.
- [speedcuber-timer](https://github.com/SpeedcuberOSS/speedcuber-timer) - Offline-first React Native timer for Android and iOS. `TypeScript` · ⭐11.
- [CubicTimer](https://github.com/hato-ya/CubicTimer) - Fork of Twisty Timer adding external Stackmat support. `Java` · ⭐21.

## Trainers and Practice Tools

- [roux-trainers](https://github.com/onionhoney/roux-trainers) - Full Roux suite: first-block analysis, CMLL drilling and LSE practice with random-state scrambles. `TypeScript` · ⭐63.
- [Alg-Trainer](https://github.com/tao-yu/Alg-Trainer) - General algorithm memorization trainer with smart-cube input. `JavaScript` · ⭐46.
- [zbll](https://github.com/Roman-/zbll) - Trainer for ZBLL recognition and execution. `JavaScript` · ⭐12.
- [pll_recognition_trainer](https://github.com/Roman-/pll_recognition_trainer) - Adaptive, keyboard-driven two-sided PLL recognition drills. `JavaScript` · ⭐4.
- [crystalcube](https://github.com/ericx20/crystalcube) - CFOP cross and ZZ EO trainers with a 3D viewer and an optimal-solution solver. `TypeScript` · ⭐12.
- [F2LTrainer](https://github.com/Dave2ooo/F2LTrainer) - Svelte F2L trainer with 3D rendering and Bluetooth cube support. `TypeScript` · ⭐8.
- [CubicDB](https://github.com/isaacvr/cubicdb) - Algorithm database, timer, PLL trainer and puzzle simulator in one app, with csTimer and CubeDesk import. `TypeScript` · ⭐10.
- [cfop-trainer](https://github.com/bytemain/cfop-trainer) - Cross-platform CFOP trainer driven by GAN smart-cube move data. `TypeScript`.
- [mem](https://github.com/limabeans/mem) - Commutator and memorization trainer aimed at competitive 3BLD, with parity and twist control. `Java` · ⭐5.
- [TrainBLD](https://github.com/RotoHands/TrainBLD) - 3BLD timer and reconstructor with per-algorithm timing and smart-cube support. `JavaScript` · ⭐3.
- [bld-ninja](https://github.com/simonkellly/bld-ninja) - Integrated 3BLD training suite with smart-cube timing and DNF analysis. `TypeScript` · ⭐3.
- [memo-trainer](https://github.com/simonkellly/memo-trainer) - Minimal audio and visual memorization trainer for blindfolded solving. `TypeScript`.
- [3bld-lettering-scheme-trainer](https://github.com/VinEdw/3bld-lettering-scheme-trainer) - Drills your personal 3BLD lettering scheme until it is automatic. `JavaScript`.
- [bld-memo-maker](https://github.com/Ronan-H/bld-memo-maker) - Helps build a letter-pair word and image list for BLD memorization. `Java`.

## Solve Analytics

- [csTimer-Analyzer-web](https://github.com/Somnia1337/csTimer-Analyzer-web) - Client-side Rust and WebAssembly analyzer for csTimer exports; nothing leaves the browser. `Rust` · ⭐8.
- [csTimerAnalyst](https://github.com/NorbertCode/csTimerAnalyst) - Python CLI and GUI for means, trends and time-spent stats from csTimer CSVs. `Python`.
- [csGrapher](https://github.com/SierpinskiBrot/csGrapher) - Graphs and charts from exported csTimer solve data. · ⭐3.
- [reconstructions](https://github.com/jonatanklosko/reconstructions) - Web tool for building and annotating solve reconstructions, plus a reusable solution analyzer. `JavaScript` · ⭐12.

## Solvers

### 3x3x3

- [Cube Explorer](https://github.com/hkociemba/CubeExplorer) - Herbert Kociemba's classic Windows solver and analysis tool, the reference implementation of the two-phase algorithm. `Pascal` · ⭐295.
- [RubiksCube-TwophaseSolver](https://github.com/hkociemba/RubiksCube-TwophaseSolver) - Kociemba's own Python two-phase solver, averaging under 19 moves. `Python` · ⭐751.
- [kociemba](https://github.com/muodov/kociemba) - Pure Python and pure C ports of the two-phase algorithm, the usual pip-installable choice. `Python` · ⭐645.
- [min2phase](https://github.com/cs0x7f/min2phase) - Chen Shuang's heavily optimized Java two-phase search, the solver behind csTimer and many others. `Java` · ⭐338.
- [min2phase.js](https://github.com/cubing/min2phase.js) - JavaScript packaging of min2phase for browsers and npm. `JavaScript` · ⭐4.
- [rob-twophase](https://github.com/efrantar/rob-twophase) - Multi-threaded C++ two-phase solver tuned for sub-second solving robots. `C++` · ⭐146.
- [qphase](https://github.com/efrantar/qphase) - Solver behind the fastest robot to solve an unmodified, non-magnetic cube. `C++` · ⭐12.
- [cube20src](https://github.com/rokicki/cube20src) - Tomas Rokicki's source for the proof that God's Number is 20 in the half-turn metric. `CWEB` · ⭐35.
- [twophase.js](https://github.com/rokicki/twophase.js) - JavaScript port of the two-phase solver derived from the cube20 code. `JavaScript` · ⭐5.

### Other Puzzles

- [rubiks-cube-NxNxN-solver](https://github.com/dwalton76/rubiks-cube-NxNxN-solver) - Reduction-method solver for any NxNxN cube, tested up to 17x17x17. `Python` · ⭐105.
- [TPR-4x4x4-solver](https://github.com/cs0x7f/TPR-4x4x4-solver) - Three-phase reduction solver for the 4x4x4. `Java` · ⭐32.
- [sq12phase](https://github.com/cs0x7f/sq12phase) - Two-phase Square-1 solver and random-state scrambler, used by TNoodle. `Java` · ⭐8.
- [sq1.js](https://github.com/lgarron/sq1.js) - JavaScript Square-1 solver adapted into a WCA-style scrambler. `JavaScript` · ⭐1.
- [clock](https://github.com/cs0x7f/clock) - Rubik's Clock solver. `Java` · ⭐2.
- [RubiksClockSolver](https://github.com/Nyanyan/RubiksClockSolver) - Independent Python solver for the Rubik's Clock. `Python` · ⭐1.
- [pyraminx-solver](https://github.com/nilaymaj/pyraminx-solver) - Algorithmic and optimal BFS Pyraminx solvers. `Python` · ⭐2.

## Fewest Moves (FMC)

- [nissy](https://github.com/sebastianotronto/nissy) - Sebastiano Tronto's cube solver and FMC assistant: optimal solutions and substep analysis (nissy.tronto.net). `C` · ⭐43.
- [nissy-classic](https://github.com/sebastianotronto/nissy-classic) - The stable, original Nissy, kept alive while the rewrite lands. `C` · ⭐13.
- [nissy-core](https://github.com/sebastianotronto/nissy-core) - Next-generation Nissy engine with the H48 optimal solver and C++, Python and WebAssembly bindings. `C` · ⭐9.
- [insertionfinder](https://github.com/xuanyan0x7c7/insertionfinder) - Finds and optimizes insertions to shorten an FMC skeleton. `C++` · ⭐17.
- [333.fm](https://github.com/Baiqiang/333.fm) - The current Insertion Finder web app and FMC practice site. `TypeScript` · ⭐13.
- [cubelib](https://codeberg.org/joba/cubelib) - Rust FMC library and CLI with subgroup-transition solvers, powering several FMC sites. `Rust` · ⚠️ the [GitHub mirror](https://github.com/Jobarion/cubelib) is archived; development moved to Codeberg.
- [fewestmov.es](https://github.com/Baiqiang/fewestmov.es) - The earlier Insertion Finder frontend, superseded by 333.fm. `JavaScript` · ⭐6 · ⚠️ archived.

## Visualization and Rendering

- [cubing.js](https://github.com/cubing/cubing.js) - The core modern library: alg parsing, scramble generation, puzzle geometry and the `<twisty-player>` 3D viewer. `TypeScript` · ⭐350.
- [Twizzle](https://twizzle.net) - Alg viewer, editor and reconstruction player built on cubing.js; successor to alg.cubing.net.
- [alg.cubing.net](https://github.com/cubing/alg.cubing.net) - The previous-generation alg and reconstruction viewer, still linked from thousands of reconstructions. `JavaScript` · ⭐203 · 💤 frozen.
- [VisualCube](https://github.com/Cride5/visualcube) - Conrad Rider's PHP image API, the source of most cube diagrams on the internet. `PHP` · ⭐162 · 💤 dormant.
- [visualcube (JS)](https://github.com/tdecker91/visualcube) - TypeScript port that renders VisualCube-style SVG diagrams client-side. `TypeScript` · ⭐50.
- [puzzle-gen](https://github.com/tdecker91/puzzle-gen) - Generates 3D-look images of 3x3, Pyraminx, Skewb, Megaminx and Square-1. `TypeScript` · ⭐44.
- [Roofpig](https://github.com/larspetrus/Roofpig) - Embeddable animated cube for blog posts and documentation. `CoffeeScript` · ⭐125 · 💤 dormant.
- [AnimCubeJS](https://github.com/cubing/AnimCubeJS) - JavaScript port of Josef Jelinek's classic AnimCube applet. `JavaScript` · ⭐37.
- [reconstruction-database](https://github.com/justinj/reconstruction-database) - Long-running catalogue of solve reconstructions. `Ruby` · ⭐11.

## Simulators and Computer Vision

- [rubik-js](https://github.com/joews/rubik-js) - Three.js cube simulation with drag-to-turn and animated solve replay. `JavaScript` · ⭐96.
- [VirtualCube](https://github.com/wrandelshofer/VirtualCube) - Werner Randelshofer's interactive JS puzzles, descendants of his Java CubeTwister lineage. `JavaScript` · ⭐16.
- [CubeSimulators](https://github.com/oyyq99999/CubeSimulators) - Keyboard-controlled 2x2 to 27x27 simulator with a WCA-style timer, built for virtual speedsolving and BLD. `Java` · ⭐3.
- [qbr](https://github.com/kkoomen/qbr) - Webcam cube solver: OpenCV sticker detection with calibration and a Kociemba backend. `Python` · ⭐659.
- [Rubik-Cube-Wizard](https://github.com/AndroidSteve/Rubik-Cube-Wizard) - Android AR app that recognizes a physical cube and overlays solve guidance. `Java` · ⭐30.

## Smart Cubes and Bluetooth

- [gan-web-bluetooth](https://github.com/afedotov/gan-web-bluetooth) - The reference library for GAN smart cubes and GAN smart timers over Web Bluetooth. `TypeScript` · ⭐101.
- [gan-cube-sample](https://github.com/afedotov/gan-cube-sample) - Working demo app showing how to drive gan-web-bluetooth. `TypeScript` · ⭐29.
- [smartcube-web-bluetooth](https://github.com/poliva/smartcube-web-bluetooth) - One Web Bluetooth interface across GAN, GiiKER, GoCube, MoYu and QiYi cubes. `TypeScript` · ⭐13.
- [qiyi_smartcube_protocol](https://github.com/Flying-Toast/qiyi_smartcube_protocol) - Reverse-engineered documentation and implementation of the QiYi smart cube protocol. `Rust` · ⭐48.
- [qysc-web](https://github.com/simonkellly/qysc-web) - Web Bluetooth client for QiYi smart cubes, succeeded by [btcube-web](https://github.com/simonkellly/btcube-web). `TypeScript` · ⚠️ archived.
- [gocube-protocol](https://github.com/oddpetersson/gocube-protocol) - Written specification of the GoCube BLE services and message formats. `Markdown` · ⭐21.
- [giiker](https://github.com/hakatashi/giiker) - JavaScript wrapper for the GiiKER smart cube. `JavaScript` · ⭐37.
- [smart-cube-timer](https://github.com/hakatashi/smart-cube-timer) - Timer that reconstructs and analyzes each solve live from a GiiKER cube. `JavaScript` · ⭐73.
- [xiaomi-mi-smart-rubik-cube](https://github.com/wachino/xiaomi-mi-smart-rubik-cube) - Connecting to and reading state from the Xiaomi Mi smart cube. `JavaScript` · ⭐64.
- [esp32-smartcube](https://github.com/playfultechnology/esp32-smartcube) - ESP32 firmware that talks to BLE smart cubes, for escape rooms and installations. `C++` · ⭐31.
- [wisblock-smartcube-companion](https://github.com/xoseperez/wisblock-smartcube-companion) - Standalone hardware companion timer for GAN, GoCube and GiiKER cubes. `C++` · ⭐14.
- [gan-cube-visualizer](https://github.com/songkeys/gan-cube-visualizer) - React and Three.js live visualizer for GAN cube state. `TypeScript`.
- [cuble.js](https://github.com/cubing/cuble.js) - The original standalone Bluetooth cube module, now folded into cubing.js. `TypeScript` · ⭐21 · ⚠️ archived.

## Timing Hardware and Stackmat

- [stackmat.js](https://github.com/timhabermaas/stackmat.js) - Decodes the Stackmat audio-jack signal in the browser via the Web Audio API. `CoffeeScript` · ⭐28.
- [stackmat](https://github.com/stilesdev/stackmat) - Modern TypeScript rewrite of the same idea, published to npm. `TypeScript` · ⭐7.
- [StackmatTimer](https://github.com/PaddyCo/StackmatTimer) - Arduino library for reading a Stackmat timer's data line. `C++` · ⭐8.
- [StackmatLink](https://github.com/liusonwood/StackmatLink) - ESP32-S3 bridge that makes a wired Stackmat talk to csTimer wirelessly by emulating a smart cube. `C++` · ⭐4.
- [NyanTimer](https://github.com/Nyanyan/NyanTimer) - DIY Stackmat-protocol competition timer, hardware and firmware. `C++` · ⭐11.
- [PiMatTimer](https://github.com/mrusse/PiMatTimer) - Full-featured cube timer for Raspberry Pi. `Python` · ⭐3.
- [stackmat-python](https://github.com/coder13/stackmat-python) - Python module for reading Stackmat signals. `Python` · ⭐2.

## Robots

- [HighFrequencyTwister](https://github.com/jayflatland/HighFrequencyTwister) - The record-setting 0.38s solving machine by Jay Flatland and Paul Rose. `C` · ⭐156.
- [CUBOTino](https://github.com/AndreaFavero71/CUBOTino_base_version) - Small, cheap, 3D-printable autonomous solver with a full build guide; see also the [maintained scripts](https://github.com/AndreaFavero71/cubotino) and the [micro version](https://github.com/AndreaFavero71/CUBOTino_micro). `Python` · ⭐124.
- [squidcuber](https://github.com/efrantar/squidcuber) - The fastest LEGO cube-solving robot, averaging about one second. `Python` · ⭐84.
- [Cube-Solver](https://github.com/matt2uy/Cube-Solver) - Well-documented Arduino solving robot. `C++` · ⭐73.
- [CubeSpinner](https://github.com/c0pperdragon/CubeSpinner) - Solver built entirely on a LEGO Mindstorms EV3 kit. `C` · ⭐53.
- [cubot](https://github.com/g20150120/cubot) - Compact solving robot with vision and motor control. `C++` · ⭐37.
- [Arduino-RubikSolver](https://github.com/EmanGM/Arduino-RubikSolver) - Cube solver running on a plain Arduino Uno. `Java` · ⭐36.
- [Rubik-s-Cube-Solver-2.0](https://github.com/aaedmusa/Rubik-s-Cube-Solver-2.0) - Solving robot driven by six drone motors. `C++` · ⭐32.
- [mirrcub3r](https://github.com/efrantar/mirrcub3r) - First LEGO robot to solve a random cube in under one second. `Python` · ⭐13.
- [MultiCuberX](https://github.com/Horia73/MultiCuberX) - LEGO robot that solves 3x3, 4x4 and 5x5 cubes. `Python` · ⭐2.

## Data, APIs and Statistics

- [wca-rest-api](https://github.com/robiningelbrecht/wca-rest-api) - Unofficial REST API that republishes the WCA export as static JSON, updated daily. `PHP` · ⭐23.
- [wca_statistics](https://github.com/jonatanklosko/wca_statistics) - Build kit for generating cubing rankings and statistics pages from the export. `Ruby` · ⭐23.
- [statistics](https://github.com/thewca/statistics) - The code behind statistics.worldcubeassociation.org. `Java` · ⭐15.
- [wca-ipy](https://github.com/Logiqx/wca-ipy) - Notebooks producing the senior cubing rankings published at wca-seniors.org. `Jupyter Notebook` · ⭐9.
- [wca-data-tools](https://github.com/pochmann/wca-data-tools) - Python tooling to keep a local WCA database in sync with the export and compute statistics on it. `Python` · ⭐4.
- [WCA-Stats](https://github.com/sam596/WCA-Stats) - Scripts and site generating extended statistics, including Kinch Ranks. `Shell` · ⭐4.
- [some-wca-stats](https://github.com/GuidoDipietro/some-wca-stats) - Collection of ready-made SQL queries against the WCA database. `SQL` · ⭐3.
- [Comp-Kinch](https://github.com/AlphaSheep/Comp-Kinch) - Kinch-style overall rankings computed per competition. `JavaScript` · ⭐2.
- [h3tz/wca-api](https://github.com/h3tz/wca-api) - Python wrapper for competition, competitor and record lookups. `Python` · ⭐2.
- [WCA-Queries](https://github.com/NoahSwor/WCA-Queries) - Annotated SQL queries for exploring the export. `SQL` · ⭐1.
- [wca_db](https://github.com/maxidragon/wca_db) - Web tool for querying the WCA database export: ad-hoc SQL, competitor relations, milestones and best ranks. `TypeScript` · ⭐1.
- [wca-stats-helper](https://github.com/louismeunier/wca-stats-helper) - Auto-updating JSON snapshots of WCA rankings, so you can skip standing up a database. `JavaScript`.
- [unofficial-wca-mcp-server](https://github.com/YuchengMaUTK/unofficial-wca-mcp-server) - MCP server exposing WCA data to AI assistants. `Python` · ⭐1.

## Community Platforms and Databases

- [LetsCube](https://github.com/coder13/LetsCube) - Real-time multiplayer racing against other cubers, built on React and Socket.IO. `JavaScript` · ⭐30.
- [cubers.io](https://github.com/euphwes/cubers.io) - Weekly online competitions with WCA events plus a rotating cast of bonus events. `Python` · ⭐30.
- [algdb](https://github.com/cubing/algdb) - Open algorithm database for twisty puzzles. `TypeScript` · ⭐25.
- [Cubing Contests](https://cubingcontests.com) - Platform for running and ranking unofficial events and records.
- [cuberoot.me](https://github.com/2017YANR02/cuberoot.me) - Browser hub combining solvers, trainers and WCA stats lookups. `TypeScript` · ⭐13.
- [unofficial.cubing.net](https://github.com/cubing/unofficial.cubing.net) - Results tracker for unofficial events held alongside WCA competitions. `TypeScript` · ⭐1.
- [h2h](https://github.com/ShidemantleJ/h2h) - Head-to-head comparison of any two competitors' WCA histories. `JavaScript` · ⭐1.
- [SpeedCubeDB](https://www.speedcubedb.com) - Algorithm sets, puzzle database and hardware information.
- [AlgDB.net](https://algdb.net) - Long-standing community algorithm database for every major method.

## Bots

- [wca-bot](https://codeberg.org/Nogesma/wca-bot) - Discord bot announcing new records and newly announced competitions; the GitHub mirror is archived. `Rust`.
- [WCANotifiBot](https://github.com/saranshgrover/WCANotifiBot) - Telegram notifications during WCA competitions. `Python`.

## Libraries by Language

*For TypeScript, cubing.js (under Visualization and Rendering) is the default choice; the libraries below cover the rest.*

- [cube.js](https://github.com/ldez/cubejs) - **JavaScript.** Cube model plus a two-phase solver, and the origin of many random-state scramblers. `JavaScript` · ⭐355.
- [PyCuber](https://github.com/adrianliaw/PyCuber) - **Python.** Pure-Python cube representation, formulas and solver. `Python` · ⭐207.
- [pglass/cube](https://github.com/pglass/cube) - **Python.** Cube implementation and solver published on PyPI as `rubik`. `Python` · ⭐174.
- [RubikSwift](https://github.com/JaviSoto/RubikSwift) - **Swift.** Cube API with a genetic-algorithm solver. `Swift` · ⭐79.
- [CubeSimRS](https://github.com/V-Wong/CubeSimRS) - **Rust.** NxNxN simulation and solving via Thistlethwaite's algorithm. `Rust` · ⭐25.
- [twentyseven](https://github.com/Lysxia/twentyseven) - **Haskell.** Two-phase and optimal solvers with precomputed tables. `Haskell` · ⭐21.
- [rubikmaster](https://github.com/akiradeveloper/rubikmaster) - **Rust.** Matrix-based cube state, a notation parser and a Yew visualizer. `Rust` · ⭐17.
- [RubiksCube](https://github.com/Uzi-Granot/RubiksCube) - **C#.** WPF 3D cube model, animation and solver for .NET. `C#` · ⭐14.
- [gocube](https://github.com/unixpickle/gocube) - **Go.** Cube modelling with phase-based and block solvers. `Go` · ⭐6.
- [twister](https://github.com/scottbedard/twister) - **TypeScript.** Puzzle state modelling library behind speedcube.site. `TypeScript` · ⭐3.
- [min2phaseCXX](https://github.com/lilborgo/min2phaseCXX) - **C++.** Port of min2phase for native projects. `C++` · ⭐14.

## Notation and Parsing

- [cube-notation-normalizer](https://github.com/Zahajki/cube-notation-normalizer) - PEG parser that normalizes turns, slices, rotations, comments, commutators and conjugates into one canonical form. `JavaScript`.
- [scramble-utils](https://github.com/msrose/scramble-utils) - Monorepo of scramble generator, parser and formatting packages. `JavaScript` · ⭐5 · 💤 dormant.

## Command Line and Fun

- [rs-cube](https://github.com/doprz/rs-cube) - Interactive 3D ASCII cube rendered in your terminal. `Rust` · ⭐12.
- [rubik](https://github.com/sakhnik/rubik) - Interactive terminal cube with keyboard and mouse control. `C` · ⭐1.
- [Cubically](https://esolangs.org/wiki/Cubically) - Esoteric programming language whose entire memory model is a Rubik's Cube.
- [Solve a Rubik's cube on Rosetta Code](https://rosettacode.org/wiki/Solve_a_Rubik%27s_cube) - The same problem, solved in dozens of languages, side by side.

## Learning Resources

- [WCA Regulations](https://www.worldcubeassociation.org/regulations) - The rules every competition runs on; required reading before you build competition software.
- [WCA developer docs](https://docs.worldcubeassociation.org) - Knowledge base for the WCA API, OAuth, the results export and the database schema.
- [Speedsolving Wiki](https://www.speedsolving.com/wiki) - The community's encyclopedia of methods, terminology, events and history.
- [J Perm](https://jperm.net) - Free algorithm sheets and tutorials that most modern cubers learn from.
- [CubeSkills](https://www.cubeskills.com) - Feliks Zemdegs's tutorials and algorithm resources, much of it free.
- [Ruwix](https://ruwix.com) - Reference on notation, puzzle types and solution methods.
- [Pure Cube](https://rubik33.xyz) - Free interactive 3D tutorial that teaches the whole 3x3 cube with only 4 formulas, in 5 languages.
- [Cubzor](https://www.cubzor.com) - Free camera and manual solver for 3x3, 2x2, Megaminx, Pyraminx and Skewb with a step-by-step 3D solution, plus a timer and a 3D practice cube, in 27 languages.
- [List of open-source cubing software](https://www.speedsolving.com/threads/list-of-open-source-cubing-related-software.85759) - The long-running forum thread this list grew out of.

## Related Lists

- [awesome-rubiks-cube](https://github.com/nirajpandkar/awesome-rubiks-cube) - Beginner-facing list of tutorials, methods, shops and forums; complements the developer focus here.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first: one entry per pull request, a short factual description, and a link that resolves.

