# BLOXCreate - Source Code Analysis

![BLOXCreate-Source-Code Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (JavaScript/PHP)"]
        UI["game.models.js, game.models.js"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["public_html, .logs, docs"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Three.js"]
        Audit["[AUDIT] No CI/CD workflow (.github/workflows)"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## Overview
**BLOXCreate** is a PHP-based web platform designed as a "Roblox Revival" or clone. It provides a community site for game discovery, character customization, and social interaction, mimicking the core experience of early-to-mid era Roblox. The project dates back to early 2017.

## Project Details
- **Era**: Circa 2017
- **Technology Stack**: PHP, MySQL, Apache (`.htaccess`), JavaScript (jQuery), CSS (Materialize CSS framework).
- **Core Functionality**: User registration, character customization, marketplace, forums, and a virtual economy.

## Repository Structure
- **public_html/**: The root directory for all web-facing assets.
    - `index.php`: The home page, featuring user status updates and announcements.
    - `header.php` / `footer.php`: Reusable layout components.
    - `Market/`: Logic and assets for the item shop (clothing, hats, hair).
    - `Customize/`: The avatar editor, allowing users to layer items onto their character.
    - `Forum/`: A multi-threaded discussion board implementation.
    - `Games/`: A repository/listing for game servers.
    - `api/`: Backend endpoints for client or site communication.
    - `Site/`: Core configurations and initialization scripts (e.g., `init.php`).
- **BloxCreateDB.sql**: The complete database schema, including tables for `users`, `items`, `friends`, `groups`, and `messages`.

## Key Features & Logic
- **Avatar System**: Found in `index.php` and `Customize/`, the system layers transparent PNGs (`hair`, `hat`, `outfit`) over a base `Avatar.png` to generate a custom character preview.
- **Virtual Economy**: Users earn and spend "Emeralds" (visible in `header.php` as `$myu->emeralds`) to buy items from the Catalog/Market.
- **Social Integration**: Includes a messaging system, friend requests, and player trading logic.
- **Moderation**: An `Admin/` directory contains tools for site staff to manage users and content.

## Technical Implementation
- **Data Persistence**: Heavy reliance on a MySQL backend with procedural PHP queries (evident in `init.php` and `header.php`).
- **Templating**: Procedural PHP `include` statements for layout management.
- **Styling**: Uses the "Materialize" framework for a clean, card-based responsive design.

## How to Explore
1.  **BloxCreateDB.sql**: Import this into a MySQL server to understand the data relationships.
2.  **public_html/index.php**: The main entry point for logged-in users.
3.  **public_html/Site/init.php**: The central configuration file where database connections and global objects are defined.
