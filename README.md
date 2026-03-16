📟 PROJECT: TERMINAL_VOTE // NEO-BRUTALIST ENGINE
Overview

TERMINAL_VOTE is a high-octane, local-multiplayer voting application engineered for social games, tabletop sessions, and elimination-style challenges. Rejecting the homogenized, "AI-slop" design trends of the modern web, this project embraces Neo-Brutalism and Cyber-Industrial aesthetics to provide a raw, tactile, and high-impact user experience.

The Design Philosophy

The UI is forged in a high-contrast palette of Obsidian Black, Neo-Green (#CCFF00), and Neo-Yellow (#FAFF00). By utilizing sharp edges, heavy borders, and a CRT-style scanline overlay, the app transforms a standard mobile device into a gritty digital terminal. Every interaction—from the tactile button-press shifts to the monospace typography—is designed to feel like a high-stakes encryption protocol rather than a standard web form.

Core Functionality

The application guides a group of players through a three-stage lifecycle:

SYSTEM_BOOT: The organizer initializes the session by defining the player count and registering operative names.

ENCRYPTED_VOTING: The system enters a loop, prompting each player to take control of the terminal. A Privacy Intermission screen acts as a buffer, ensuring that no voter’s choices are visible to the rest of the group during the device hand-off.

DATA_REVEAL: Once the final ballot is cast, the system decrypts the results, displaying the winners in high-contrast blocks.

Logic & Constraints

To ensure game integrity and strategic depth, the system enforces strict voting rules:

Anti-Self-Sabotage: The terminal automatically filters out the current voter’s name; operatives cannot vote for themselves.

Unique-Target Protocol: Players must cast two votes per turn. To prevent "point-stacking" on a single individual, the system blocks duplicate entries, forcing the selection of two distinct targets.

Dynamic Verdict: The results engine identifies the top two players. If a tie occurs for the lead or runner-up positions, the interface dynamically expands to show all tied operatives.

Technical Implementation

Built with a "Zero-Dependency" mindset, the project is a single-file solution using Vanilla JavaScript and Tailwind CSS. It is fully responsive, lightweight, and requires no server-side processing, making it the perfect tool for instant deployment in any environment.
