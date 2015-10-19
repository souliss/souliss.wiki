#SoulissApp RoadMap

The app has gone through 4 Android versions, avoiding bugs, refactors and evolution of the Android framework. It has been suspended, blamed, misused, changed. So much.

Now it's time for a face-lift, re-designing the main screen (_launcher_). It will be made up from a _StaggeredGridView_ dynamically, letting the user to chose which (_tiles_) are to be shown and where. Drag&Drop behaviour will be implemented to sort tiles and swipe will remove them. App's menus will be inflated with a new "add to..." option: **add to main screen**.

##Tiles design

* **TAG** will be adopted the same square group view used in TAG screen, with same behaviour. Tapping on it will bring up the TAG detail panel.

* **Static Buttons** the buttons currently shown: "scenes", "Programs" and "Manual". These need to be small, and shall not be removed

* **Info Panels** Cardviews used to show dynamic info: cached address, location, background service info etc. To be implemented: weather panel, Average temp panel

* **Typical** a concrete device can be added to the main screen, enabling super fast one-tap commands. A minimal view should be used here, similar to the one inside TAG detail panel.