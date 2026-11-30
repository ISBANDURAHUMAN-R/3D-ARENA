## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/3D-ARENA/actions/workflows/ci.yml"><img src="https://github.com/ISBANDURAHUMAN-R/3D-ARENA/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>   <img src="https://img.shields.io/badge/Three.js-r128-000000?logo=threedotjs&logoColor=white" alt="Three.js r128">   <img src="https://img.shields.io/badge/WebGL-3D-990000?logo=webgl&logoColor=white" alt="WebGL">   <img src="https://img.shields.io/badge/Web%20Audio-API-4A90E2" alt="Web Audio API">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⬢ Technologies Used

*List tech.*

➴ System Architecture

```mermaid
graph TD
    subgraph CoreLoop ["Render Loop (60 FPS)"]
        Clock["Three.js\nClock\n/<br/>DeltaTime\n"] --> Update["Update<br/>Subsystems\n\n"]
        Update --> Render["WebGLRenderer<br/>Pas\n\ns"]
    end

    subgraph InputState ["Dual Input Manager"]
        Keyb["Keyboard &<br/>Mouse"] --> InputBus["Input\nAction<br/>Sta\nte"]
        Touch["Virtual\nTouch<br/>St\nick"] --> InputBus
        InputBus --> CombatSM["Combat\nState\nMachine<br/>Com\nbo,\nRoll, Parry"]
    end

    subgraph WorldScene ["Three.js Scene Graph"]
        Scene["Scene Root"] --> Arena["Suspended<br/>Gothic\\nnArena"]
        Scene --> Knight["Player\nModel\n&<br/>Skeleton"]
        Scene --> Bosses["Boss\nMulti-Phase<br/\n>Contro\nllers"]
        Scene --> FX["Particle\nSystems<br/\n>&\nLighting"]
    end

    subgraph AudioEngine ["Procedural Web Audio"]
        CombatSM --> Synth["Oscillator\n&<br/>Noi\nse Synth"]
        Bosses --> Synth
        Synth --> Gain["Gain &<br/>Reverb"]
        Gain --> Destination["Audio\nOutput<br/>Des\ntination\n"]
    end

    CombatSM --> Knight
    Update --> CombatSM
    Update --> Bosses
    Update --> FX
```

```mermaid
flowchart LR
    Serve["Serve\nStatic\nFiles<br/>&\nOpen\nBrowser"] --> Select["Choose\nBoss\n&<br/>Input\nScheme"]
    Select --> Combat["Execute\nCombos,<br/>\nDodges &\nParries"]
    Combat --> Phase2["Trigger\nBoss<br/>Pha\nse 2\nShift"]
    Phase2 --> Victory["Defeat\nBosses\n&<br/>Clear\nSanctum"]
```

```mermaid
graph TD
    subgraph CoreLoop ["Render Loop (60 FPS)"]
        Clock["Three.js Clock\n/<br/>DeltaTime"] --> Update["Update<br/>Subsystems\n"]
        Update --> Render["WebGLRenderer<br/>Pas\ns"]
    end

    subgraph InputState ["Dual Input Manager"]
        Keyb["Keyboard &<br/>Mouse"] --> InputBus["Input\nAction<br/>State"]
        Touch["Virtual\nTouch<br/>Stick"] --> InputBus
        InputBus --> CombatSM["Combat State\nMachine<br/>Combo,\nRoll, Parry"]
    end

    subgraph WorldScene ["Three.js Scene Graph"]
        Scene["Scene Root"] --> Arena["Suspended<br/>Gothic\nArena"]
        Scene --> Knight["Player Model\n&<br/>Skeleton"]
        Scene --> Bosses["Boss\nMulti-Phase<br/>Contro\nllers"]
        Scene --> FX["Particle\nSystems<br/>&\nLighting"]
    end

    subgraph AudioEngine ["Procedural Web Audio"]
        CombatSM --> Synth["Oscillator\n&<br/>Noise Synth"]
        Bosses --> Synth
        Synth --> Gain["Gain &<br/>Reverb"]
        Gain --> Destination["Audio\nOutput<br/>Destination\n"]
    end

    CombatSM --> Knight
    Update --> CombatSM
    Update --> Bosses
    Update --> FX
```

```mermaid
flowchart LR
    Serve["Serve Static\nFiles<br/>& Open\nBrowser"] --> Select["Choose Boss\n&<br/>Input Scheme"]
    Select --> Combat["Execute\nCombos,<br/>Dodges &\nParries"]
    Combat --> Phase2["Trigger\nBoss<br/>Phase 2\nShift"]
    Phase2 --> Victory["Defeat Bosses\n&<br/>Clear Sanctum"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

*Installation steps.*

※ Developer

**Isbandu Rahuman R.**

## About The Project

Eclipse Sanctum is a real-time third-person 3D action boss rush game built entirely within the browser using Three.js and WebGL. Players control an armored knight atop a suspended gothic arena beneath an eclipse, engaging in combat encounters against three multi-phase boss adversaries.

## System Architecture

```mermaid
graph TD
    subgraph CoreLoop ["Render Loop (60 FPS)"]
        Clock["Three.js Clock /<br/>DeltaTime"] --> Update["Update<br/>Subsystems"]
        Update --> Render["WebGLRenderer<br/>Pass"]
    end

    subgraph InputState ["Dual Input Manager"]
        Keyb["Keyboard &<br/>Mouse"] --> InputBus["Input Action<br/>State"]
        Touch["Virtual Touch<br/>Stick"] --> InputBus
        InputBus --> CombatSM["Combat State Machine<br/>Combo, Roll, Parry"]
    end

    subgraph WorldScene ["Three.js Scene Graph"]
        Scene["Scene Root"] --> Arena["Suspended<br/>Gothic Arena"]
        Scene --> Knight["Player Model &<br/>Skeleton"]
        Scene --> Bosses["Boss Multi-Phase<br/>Controllers"]
        Scene --> FX["Particle Systems<br/>& Lighting"]
    end

    subgraph AudioEngine ["Procedural Web Audio"]
        CombatSM --> Synth["Oscillator &<br/>Noise Synth"]
        Bosses --> Synth
        Synth --> Gain["Gain &<br/>Reverb"]
        Gain --> Destination["Audio Output<br/>Destination"]
    end

    CombatSM --> Knight
    Update --> CombatSM
    Update --> Bosses
    Update --> FX
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Serve["Serve Static Files<br/>& Open Browser"] --> Select["Choose Boss &<br/>Input Scheme"]
    Select --> Combat["Execute Combos,<br/>Dodges & Parries"]
    Combat --> Phase2["Trigger Boss<br/>Phase 2 Shift"]
    Phase2 --> Victory["Defeat Bosses &<br/>Clear Sanctum"]
```

## Setup

```bash
git clone https://github.com/ISBANDURAHUMAN-R/3D-ARENA.git
cd 3D-ARENA
```

## Usage

```bash

## Serve Locally Using Python

python -m http.server 3000

## Or Serve Using Node.Js

npm start
```

Open `http://localhost:3000` in your web browser.

## Testing

The CI workflow (`Build & Asset Validation`) verifies that `index.html` and the Three.js bundle reference are present. No automated unit test suite is configured; verify gameplay manually in a WebGL-enabled browser.

## Future Improvements

- Additional boss encounters and customizable knight loadouts.
- Persistent speedrun timer and local high-score tracking.
- Gamepad API support for native controller play.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, commit your changes, and open a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

