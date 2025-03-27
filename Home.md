# SoulslikeLevelEditor plugin Documentation

**Version**: 1.0.0  
**Compatible With**: Unreal Engine 5.1+  
**Last Updated**: 2025-03-26

---

## Table of Contents
1. [Overview](#overview)
2. [Installation](#installation)
3. [Features & Usage](#features--usage)
4. [Changelog](#changelog)

---

## Overview
This plugin provides various tools for building a soulslike level.
Realtime level editing and async mesh/collision generation provides a fast and responsive way of level prototyping.

**Key Features**:
- GeometryScript based mesh generation.
- Async generation without hitches.
- Different types of mesh configurations.
- Generate collsion & Invisible walls automatically.

**Demo Video**: [YouTube Link](https://youtu.be/vj0up2yuLzs) 

---

## Installation

### From FAB
1. Open [FAB Product](https://fab.com/s/abec802475f9) and purchase
2. Open Epic Games Launcher - Unreal Engine - Library
3. Install from Fab Library

**⚠️ Note**: Always back up your project before installing new plugins.

---

## Features & Usage

### Core Functionality
| Module | Type | Description |
|---------|-------------|-----|
| SoulslikeLevel | Runtime | Provides runtime classes. |
| SoulslikeLevelEditor | Editor | Provides operations in the editor mode. |

### Manage Mode
Tools in the *Manage* mode should be self-explanatory. Feel free to test them around.
| Tool| Description |
|--------|------------|
| New | ![image](https://github.com/user-attachments/assets/031e18aa-3b5f-43d8-92e5-0cd7edee5d0d) |
| Add | ![image](https://github.com/user-attachments/assets/241d0598-271b-4620-a4c2-46222270fab3) |
| Select | ![image](https://github.com/user-attachments/assets/23149471-6f09-49ff-8a61-b58a35bccd15) |
| Connect | ![image](https://github.com/user-attachments/assets/fe6483f6-972c-4952-ab7d-101b06c5f46d) |
| Delete tool | ![image](https://github.com/user-attachments/assets/cd10b103-ad53-4aee-89a4-d02f9e41550d) |

### Generate Mode
Tools in *Generate* mode are for various types of mesh/actor generations.
More details in the tutorial video.
| Tool | Description |
|------|-------------|
| Geo |  ![image](https://github.com/user-attachments/assets/5fc4d3fa-c39c-4f68-a108-6025a79190bb) |
| Deco |  ![image](https://github.com/user-attachments/assets/89d5ca8d-7d45-4ba9-bcb6-04795edd5546) |
| Volume | ![image](https://github.com/user-attachments/assets/806ce526-572b-4c14-a859-5522f42e7aa9) |
| Bake | ![image](https://github.com/user-attachments/assets/13b9c143-0166-4d4e-b4fb-42ce821fcaa2) |

### Core Mesh Types
Core mesh types provide mesh functionalities for building the level mesh.

![image](https://github.com/user-attachments/assets/0b2893f4-9e11-4330-bb58-11faac4b0165)

![image](https://github.com/user-attachments/assets/d619c385-253b-430b-bc3b-db74d5a4d813)

| MeshType | Type | Description | Sample |
|---------|-------------|-----|------|
| Floor | Box or Cylinder | Adjust the *FloorThickness* options to build basic level areas. | ![image](https://github.com/user-attachments/assets/a67875d5-dcb1-4965-a217-de76bc386eae) ![image](https://github.com/user-attachments/assets/13d6b263-88e0-4d14-bd2b-a998102931ad) |
| Wall| Rectangle, Spiral or Cylinder | Automatically generate different walls for Floor/Stair. | ![image](https://github.com/user-attachments/assets/826bdb14-7e2b-47a1-9786-b7858c71a5ac) ![image](https://github.com/user-attachments/assets/5fd8e127-473e-40cd-84fb-21307bbc68a5) ![image](https://github.com/user-attachments/assets/ec4cbf2a-d020-4f08-9e86-3b5900cf12ee) |
| Stair | Floating, Solid or Ladder with Solid/Fence | Connecting two level elements and generate different stair meshes for it. | ![image](https://github.com/user-attachments/assets/bef60267-3b73-40e2-8f16-1d16210593bc) ![image](https://github.com/user-attachments/assets/bd77d4a5-af7f-4149-9b8d-79a1ddbec10b) ![image](https://github.com/user-attachments/assets/d4e539fd-5801-4ad2-a5f7-a8d73803f92b) |

