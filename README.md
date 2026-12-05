
3D Memory House

An interactive 3D web experience built with **Three.js** that lets you explore a 10-room virtual house, walk up staircases, and view framed memories on the walls.

 Features
- **10 Distinct Furnished Rooms:** Entrance Hall, Living Lounge, Cozy Kitchen, Dining Room, Garden Balcony, Art Gallery, Study Library, Music Room, Starlight Bedroom, and Rooftop Terrace with custom painted walls and baseboards.
- **Interactive 3D Environment:** Proximity-triggered auto-opening doors, two walkable staircases leading to upper balconies, floating sparkle particles, and wall collision detection.
- **Animated 3D Couple & Camera Modes:** Smoothly animated walking characters with both 3rd-person follow and 1st-person view switching.
- **Interactive Photo Gallery:** Click or tap any 3D gold wall frame to open a full-size photo modal.
- **Cross-Device Controls:** Supports desktop keyboard (`WASD` / Arrow keys + mouse drag) and split thumb-friendly touch buttons for mobile screens.

Tech Stack
- HTML5, CSS3, Vanilla JavaScript
- [Three.js](https://threejs.org/) (`r160`)
- Hosted on Ubuntu with Apache2 and HTTPS (Certbot)

Local Setup
1. Clone or download this repository.
2. Create a `photos/` folder in the same directory as `index.html` and add your images named `photo1.jpeg` through `photo19.jpeg` *(excluded from version control via `.gitignore` to keep personal photos private)*.
3. Serve the directory using any static web server (such as Apache, Nginx, or VS Code Live Server) and open `index.html` in your browser.
