# EcoTrack Pro — 300+ line multi-language project

This is a **separate upgraded project**. Keep your existing `EcoTrack-Animated` GitHub repository unchanged.

## Files
- `index.html` — website structure and content
- `style.css` — responsive blue/teal dashboard styling
- `script.js` — browser calculator, charts, CSV export, dark mode, challenges, camera preview and feedback draft
- `EcoTrackServer.java` — optional local Java demo server and JSON calculation endpoint
- `EcoTrackCalculator.cpp` — standalone C++ command-line calculator

## Run the website
Open `index.html` in a browser. Internet access is needed for the Chart.js CDN chart. The calculator itself runs in the browser.

## Camera/photo preview
The camera section uses a browser file input with image capture support on compatible phones. It previews the selected image locally and does not upload or store it on a server.

## Gmail feedback setup
Open `script.js` and replace:
`YOUR_PROJECT_EMAIL@gmail.com`
with your project Gmail address. The feedback form opens an email draft; visitors must review and press Send themselves. It does not send email automatically.

## Optional Java server
Keep all website files in one folder. With a JDK installed, run:
```bash
javac EcoTrackServer.java
java EcoTrackServer
```
Then visit `http://localhost:8080`.

The Java server is a classroom demo, not production hosting. GitHub Pages hosts the static HTML/CSS/JS website but does not run this Java server.

## Optional C++ calculator
Compile with a C++17 compiler:
```bash
g++ -std=c++17 -O2 EcoTrackCalculator.cpp -o ecotrack
```
Run `./ecotrack` on macOS/Linux or `ecotrack.exe` on Windows.

The C++ program is separate from the website; it does not automatically execute inside a browser.

## GitHub: keep the old project untouched
1. Create a **new repository** named `EcoTrack-Pro-300Plus`.
2. Extract this ZIP on your computer.
3. Upload the five source files and this README into the new repository root.
4. For a public static website, open **Settings → Pages**.
5. Select **Deploy from a branch**, choose `main` and `/(root)`, then Save.
6. The website will work on GitHub Pages. Java and C++ source files remain available to view/download, but GitHub Pages will not execute them.

## Important assumptions
- 30 days are used as a simple month.
- Electricity emissions factor is an illustrative 0.70 kg CO2/kWh. Replace it with a suitable current local factor for a formal project.
- The bill uses the tariff entered by the visitor and does not model taxes, slabs, fixed charges, or utility-specific rules.
- Camera preview is local to the visitor's browser. It does not upload photos to a server.
