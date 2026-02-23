# TTRPG Local Initiative Tracker

A lightweight, purely local, browser-based combat initiative tracker tailor-made for Tabletop Roleplaying Games (TTRPGs). 

This single-file application requires zero installation, spins up instantly in any web browser, and saves all data directly to your local storage. It provides a beautiful, dark-mode, distraction-free environment to smoothly run your encounters without the need for cloud services or bloated virtual tabletops.

## Features

- **Zero Dependencies:** It's just one `intitiative_tracker.html` file. You don't need Node.js, Python, or even an internet connection. Just double-click and run!
- **Persistent Roster System:** Build a roster of your player characters and common adversaries or NPCs. They save locally in your browser, meaning you only ever have to type their names and max HP once.
- **Dynamic Active Encounters:** Easily drop entities from your Roster into the Active Encounter pane with a single click. 
- **Auto-Sorting Initiative:** Combatants are instantly and automatically sorted descending by their initiative score. 
- **Editable Initiative On-the-Fly:** When rolling new initiatives, simply click the number badge of a combatant in the Active Encounter and type the new roll. The list immediately resorts itself to reflect the new turn order.
- **Health Management:** Built-in HP trackers for every combatant, complete with color-shifting health bars, direct inputs, and quick heal/damage buttons.
- **End Combat Reset:** A simple reset button that wipes all adversaries from the board and resets your players' initiatives to 0—prepping them perfectly for the next room of the dungeon or phase of the campaign.
- **Theme:** A custom dark-slate and crimson UI built for late-night gaming sessions, employing modern web aesthetics and elegant typography.

## How to Use

1. **Download:** Grab the `intitiative_tracker.html` file from this repository.
2. **Launch:** Double-click `intitiative_tracker.html` to open it in Chrome, Firefox, Safari, or Edge. (Optional: Create a shortcut on your desktop for easy access).
3. **Build your Roster:** Use the right-hand panel to add your Player Characters and any anticipated adversaries or NPCs (labeled as Monsters).
4. **Start Combat:** When initiative is called, click the `+` icon on your roster cards to bring them into the left-hand Active Encounter pane.
5. **Set Initiative:** Click the large initiative number next to a combatant's name, type their roll, and watch the list automatically sort everyone into the correct turn order.
6. **Track Turns:** Use the highly visible "Next Turn" button to cycle the active highlight marker down the list as combat progresses.

*Note: Because this app relies on your browser's `localStorage` to save your Roster, your data will persist even if you close the tab. However, your roster will not sync across different browsers or different computers.*

## Customization

Since the application is entirely contained within one file, the styles (`<style>`) and logic (`<script>`) are extremely easy to tweak directly in any text editor if you want to alter health colors, font choices, or layout constraints.
