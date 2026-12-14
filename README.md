# Veenhuizen-builder

## Project Overview

This project explores the design of a game or interactive experience centered on **Veenhuizen**, a village in the Netherlands recognized as a UNESCO World Heritage site. The project is part of a broader effort to inform and engage visitors with the village's unique history, particularly its past as one of the Colonies of Benevolence.

The central theme is **social engineering**: the deliberate shaping of human behavior through the design of physical spaces, daily routines, and social structures.
# Veenbouwer

**A city-building game inspired by the history of Veenhuizen and the Colonies of Benevolence.**

## About the Project

Veenbouwer is a short city-building game developed as part of the GMT Small Project in collaboration with HKU, between September 2025 and January 2026.

The game is inspired by Veenhuizen, a Dutch village recognized as a UNESCO World Heritage site. Between 1818 and 1859, Veenhuizen functioned as one of the unfree Colonies of Benevolence, a social experiment intended to reform and rehabilitate people living in poverty through structured labor, strict discipline, mandatory religion, and carefully planned spatial organization.

The game explores the concept of **social engineering**: the deliberate shaping of human behavior through the design of physical spaces, daily routines, and social structures.

Players construct their own colony using historically inspired buildings and facilities. By experimenting with their placement and configuration, they can observe how different arrangements influence the lives of the fictional colonists.

The game is designed primarily for children aged 10–12 and intended to complement a visit to the Veenhuizen museum. A typical play session takes less than 10 minutes.

## Gameplay

<img width="1919" height="1078" alt="Veenhuizen_gameSS" src="https://github.com/user-attachments/assets/8151cc4a-2bdd-4d08-b7f8-c1105c828a98" />

Players build and manage their own colony by placing buildings, constructing roads, and organizing facilities within institutions.

### Buildings and Facilities

The game features several historically inspired buildings:

- **Institutions (Gestichten):** Large modular buildings where colonists and overseers live, work, receive schooling, and receive medical care.
- **Farms (Boerderijen):** Support agricultural production and enable colonists to work in the fields.
- **Fields (Akkers):** Agricultural land that must be connected to a farm to function.
- **Churches:** Represent the role of religion in the moral education and daily routines of the colonists.

Institutions can be customized by assigning different facilities to their individual modules:

- School rooms
- Infirmary rooms
- Sleeping rooms
- Workshops
- Overseer's quarters

### Economy and Management

The colony's economy is driven by five core metrics:

| Metric | Description |
|---|---|
| Money | Resources available for constructing buildings. |
| Population | Number of inhabitants in the colony. |
| Happiness | Represents the welfare of the population. |
| Control | Represents the degree of supervision over the population. |
| Morality | The main outcome metric, based on how many people are happy or working. |

Buildings influence these metrics in different ways. For example:

- Overseer's quarters increase control.
- Sleeping rooms increase population.
- Churches increase both happiness and control.
- Control encourages people to work.
- Farms allow connected fields to be worked.

Fields must be connected to a farm to function, and each farm can support a maximum of ten fields.

The game uses a seasonal progression system. Time advances continuously through four seasons, and players receive additional funding at the end of each season. This represents the external financial support provided to Veenhuizen by the Society of Benevolence, which did not manage to become financially self-sufficient.

The main objective is to maximize morality. This value increases as more inhabitants are both happy and working, and is translated into the final score at the end of the game.

## Features

- **Grid-based building system:** Place buildings of different sizes and shapes within a structured grid.
- **Modular institutions:** Customize individual sections of institutions with different facilities.
- **Road construction:** Roads automatically adapt their appearance based on neighboring objects and connectivity.
- **Economic simulation:** Building placement affects population, happiness, control, money, and morality.
- **Dependency system:** Certain buildings require connections to other buildings to function.
- **Seasonal progression:** The game world changes as time advances through the seasons.
- **NPC simulation:** Colonists move around institutions and travel to agricultural fields when working.
- **Visual feedback:** Floating text and icons communicate the immediate effects of building placement.
- **Playable tutorial:** A guided introduction teaches the core mechanics through interaction rather than written instructions.

## Implementation

The game was developed in Unity using a modular architecture that separates building data, input handling, runtime objects, grid management, and game logic.

### Architecture

The main systems are organized around the following components:

| Component | Responsibility |
|---|---|
| `BuildingScriptableObject` | Defines building properties and configuration. |
| `PlacedObject` | Represents a building placed in the game world. |
| `InputManager` | Reads and processes player input. |
| `GameManager` | Interprets player input as game actions. |
| `GridBuildingSystem` | Coordinates building placement, removal, and modular building management. |
| `Grid<TGridObject>` | Maps world positions to grid cells and manages grid data. |
| `RoadManager` | Handles road placement, connectivity, and visual updates. |
| `PreviewSystem` | Displays building placement previews. |
| `EconomyManager` | Tracks and updates the game's economic variables. |
| `SeasonManager` | Manages seasonal changes and associated visual elements. |

### Grid Building System

The `GridBuildingSystem` coordinates building placement and removal by combining grid validation, building data, and runtime object creation.

The grid is implemented as a generic `Grid<TGridObject>` class. Each cell stores information about its contents and whether an object can be placed there.

The building system supports:

- Buildings occupying multiple grid cells.
- Placement validation.
- Building removal and resource refunds.
- Road placement and connectivity updates.
- Modular buildings with individually replaceable sections.

A `PreviewSystem` provides real-time visual feedback during placement. Buildings are displayed as semi-transparent previews, with colors indicating whether the selected placement is valid.

### Modular Buildings

Institutions are implemented as modular structures consisting of a base building and multiple replaceable modules.

Each module is tracked individually within the grid while remaining part of the larger institution. Modules can be replaced with other compatible objects, allowing players to customize the institution without treating every facility as a separate building.

### Economy System

The `EconomyManager` manages economic progression and communicates changes to other systems through events.

Time progresses through four configurable seasons. At the end of each season, the economy updates and the player receives additional funding.

Building placement and removal trigger updates to the relevant economic variables. The system also tracks connected objects to enforce dependencies, such as the maximum number of fields supported by a farm.

Morality is calculated dynamically based on the number of inhabitants who are happy and working. Its maximum value scales with the population size.

### NPC Behaviour

Colonists are represented by NPCs that move around the institutions and agricultural fields.

Idle NPCs walk randomly within the institution's courtyard. When fields are reachable from the institution, working NPCs travel towards them.

Movement is implemented using Unity's `NavMeshAgent` and calculated navigation paths.

### Tutorial

The game includes a playable tutorial implemented using Unity Timeline.

The tutorial introduces mechanics gradually by:

- Restricting available actions until they are needed.
- Triggering animations and visual cues.
- Highlighting relevant interface elements.
- Pausing until the player performs the expected action.
- Providing short explanations through text panels.

Custom inverted-mask UI panels darken the screen while highlighting the area where the player should interact. Their raycast filtering ensures that input is accepted only within the highlighted region.

## Design and Historical Accuracy

Historical accuracy was an important consideration throughout development.

The Drenthe archive was used to investigate historically appropriate building types, economic values, and functional relationships between facilities.

The game deliberately simplifies historical systems to make them accessible to younger players. Its visual style is minimalist and cartoon-like, while building facades are inspired by real buildings in Veenhuizen.

The different facilities within institutions use color-coded modules to make them easy to identify.

Rather than explicitly explaining the concept of social engineering, the game communicates it through gameplay: players experiment with spatial arrangements and observe their consequences.

## Playtesting and Results

The game was tested with children aged 10–12, including participants with different levels of gaming experience.

Testing showed that:

- Children were able to understand the core mechanics within minutes.
- Players quickly learned how different buildings influenced their score.
- Children frequently replayed the game to experiment with different strategies.
- Collaborative play emerged naturally, with children discussing strategies and comparing outcomes.

The game was well received by its intended audience and the client expressed satisfaction with its historical elements.

Playtesting also led to several design changes, most notably the introduction of the modular institution system. Initially, facilities such as schools and workshops were separate buildings. Following feedback about historical accuracy, these were incorporated as replaceable modules within larger institutions.

<img width="2920" height="2604" alt="children" src="https://github.com/user-attachments/assets/de4f1735-c410-4342-9505-4caa9f452fb1" />


## Future Improvements

Several opportunities for further development were identified:

- **Camera controls:** Allow players to move the camera or switch perspectives to reduce building occlusion.
- **Extended tutorial:** Provide more detailed explanations of buildings and their economic effects.
- **More complex economy:** Introduce additional policies and mechanics that influence the colony's development.
- **Historical policies:** Explore mechanics inspired by historical practices such as mandatory religion.
- **Further playtesting:** Conduct additional testing to evaluate learning outcomes and identify improvements.

## Team and Acknowledgements

Developed as part of the GMT Small Project in collaboration with HKU.

**Team members:**
- Carolina Aranda Bassegoda
- Pepijn Luchtmeijer
- Jester de Vos
- Rue Hiemcke
- Yasmine Essanoussi
- Joy Kloppenburg

**Supervisor:** Dimme Van Der Hout

## Project Period

September 2025 – January 2026

